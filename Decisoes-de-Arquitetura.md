# Decisões de Arquitetura

Registro leve de decisões técnicas tomadas durante a implementação, com o motivo por trás de cada uma. Não é um ADR formal completo — só o suficiente pra quem revisar o código (ou o próprio autor, meses depois) entender o "porquê" sem precisar perguntar.

## Repositório dividido em `frontend/` e `backend/`, sem monorepo tooling

Sem workspaces do npm, lerna ou nx. Cada pasta tem seu próprio `package.json` independente.

**Motivo**: frontend e backend tinham deploys separados na proposta original (hoje saem numa imagem única, ver "Hospedagem na Azure"), e o projeto é desenvolvimento solo — a complexidade adicional de uma ferramenta de monorepo não se paga aqui.

## React Flow via `@xyflow/react`, não `reactflow`

O pacote npm `reactflow` (legado) foi trocado por `@xyflow/react` (v12) logo no início do setup.

**Motivo**: `reactflow` é o nome antigo do pacote; a partir da v12 o projeto foi renomeado para `@xyflow/react`, que é a versão atualmente mantida ativamente.

## IDs das tabelas são UUID, não incremental (serial)

Todas as tabelas (`users`, `projects`, `diagrams`) usam `uuid` como chave primária, gerado via `gen_random_uuid()` (extensão `pgcrypto`).

**Motivo**: evita expor informação indireta (quantidade de registros) através do ID, e facilita eventual necessidade de mesclar dados de ambientes diferentes no futuro. Trade-off aceito: índices UUID são levemente maiores que serial, irrelevante na escala deste projeto.

## Campo `level` da tabela `diagrams` é VARCHAR, não ENUM

O nível C4 do diagrama (`context`, `container`, `component`) é armazenado como `varchar(50)`, sem constraint de banco limitando os valores.

**Motivo**: o MVP suporta só até o nível Component — o Nível 4 (Code) foi retirado do escopo do MVP (ver capítulo 2.6 do RFC), mas a arquitetura foi pensada pra permitir adicioná-lo depois. Um tipo ENUM no Postgres exige uma migration pra adicionar um novo valor; VARCHAR não. A validação dos valores permitidos hoje é responsabilidade da camada de aplicação (services), não do banco.

## Cascade delete em `projects` e `diagrams`

Deletar um `user` apaga seus `projects` em cascata; deletar um `project` apaga seus `diagrams` em cascata (`ON DELETE CASCADE` nas migrations).

**Motivo**: reflete a regra de negócio definida no RFC — não faz sentido manter projetos "órfãos" sem usuário, nem diagramas sem projeto.

## Dois workflows de CI separados (frontend/backend), não um único pipeline

`.github/workflows/frontend-ci.yml` e `backend-ci.yml`, cada um disparado só quando arquivos da respectiva pasta mudam (`paths` filter).

**Motivo**: evita rodar CI de backend quando só o frontend mudou (e vice-versa) — economiza minutos de execução, relevante pro plano gratuito do GitHub Actions.

## Backend CI roda migrations contra um PostgreSQL real (service container), não mock

O job de CI do backend sobe um container `postgres:18` como serviço, roda `npm run migrate:up` de verdade contra ele, depois sobe o servidor e testa `GET /api/health`.

**Motivo**: validar sintaxe de migration não é suficiente — já apareceram bugs em projetos parecidos só quando a migration realmente roda contra um banco. O custo de manter um container Postgres no CI é baixo (GitHub Actions oferece isso nativamente via `services:`).

## SonarCloud configurado como dois projetos separados (monorepo support)

`jgtamanini_C4Diagrams_frontend` e `jgtamanini_C4Diagrams_backend`, cada um com seu próprio `sonar-project.properties`, analisados dentro dos workflows já existentes (sem criar um workflow novo só pro Sonar).

**Motivo**: frontend e backend têm linguagens/contextos de análise diferentes; separar os projetos no SonarCloud dá métricas de qualidade mais precisas do que tratar o repositório como um único projeto.

## Vulnerabilidade GHSA-qwww-vcr4-c8h2 (react-router) avaliada e não corrigida

O `npm audit` reporta uma vulnerabilidade HIGH em `react-router` (7.12.0–8.2.9), relacionada a um bypass de CSRF em modo RSC. A correção automática (`npm audit fix --force`) forçaria downgrade para `react-router-dom@7.11.0`.

**Motivo**: o advisory oficial (GHSA-qwww-vcr4-c8h2) especifica que o problema afeta apenas aplicações usando as APIs experimentais de RSC (React Server Components). Este projeto é uma SPA client-side via Vite, sem SSR e sem RSC — a superfície de ataque descrita não existe nesta aplicação. O aviso do `npm audit` persiste a cada `npm install` e é esperado até a próxima atualização de major/minor do pacote; decidimos conviver com ele em vez de fazer downgrade sem necessidade.

## JWT sem refresh token (MVP) — decisão postergada, não descartada

O RF02 implementa autenticação com um único JWT (expiração de 1h), sem
mecanismo de refresh token. Refresh token exigiria: endpoint dedicado,
armazenamento revogável no banco, cookie httpOnly (mudança de estratégia
de armazenamento do token no frontend), endpoint de logout efetivo, e
possivelmente rotação de token — um subsistema de sessão à parte.

**Motivo**: o RFC (RNF04) exige apenas JWT + bcrypt, sem especificar
refresh token. Com 5 fases restantes focadas no core do produto
(diagramação, IA, validação estrutural), o custo de implementar sessão
completa agora não se justifica frente ao cronograma. Reavaliado como
possível item de pós-MVP, caso sobre tempo ao final do projeto.
## Middleware de autenticação JWT aplicado por router, com 401 próprio (`UnauthorizedError`)

O `authenticate` valida `Authorization: Bearer <token>` e popula `req.user = { id, email }`. É aplicado com `router.use(authenticate)` em cada router protegido, não globalmente no `app.js`. Falhas viram `UnauthorizedError` → **401** com header `WWW-Authenticate: Bearer`; o algoritmo é fixado em HS256.

**Motivo**: aplicar por router mantém as rotas de `/api/auth` públicas sem lista de exceções. O erro de token já existente (`InvalidOrExpiredTokenError`) responde **400** — correto para verificação de e-mail e reset de senha, onde o token é dado de entrada — mas o JWT de sessão é credencial, então precisava de um 401 separado. Fixar HS256 bloqueia `alg: none` e troca de algoritmo (validado por teste de mutação). O middleware é stateless, sem consultar o banco por requisição; limitação aceita no MVP: não há revogação de token antes da expiração (ver ADR de refresh token acima). A falha é logada só pelo tipo do erro, nunca o token (OWASP A09).

## Projeto inexistente, de outro usuário ou com id inválido → sempre 404

Qualquer acesso a um projeto que não pertence ao usuário autenticado responde **404** com a mesma mensagem — seja porque não existe, porque é de outro usuário, ou porque o id nem é um UUID (validado no service antes da query).

**Motivo**: responder 403 para "existe, mas é de outro" revelaria a existência do recurso. Com 404 uniforme, ninguém descobre projetos alheios tentando ids (RN02 / RNF05). O filtro por `user_id` está em todas as queries do repositório (update e delete em query única, sem "busca e depois altera"), conforme o RFC §6.1. Validar o formato do UUID antes evita que o Postgres rejeite o valor e a API responda 500.

## Edição de projeto via PATCH (atualização parcial), não PUT

`PATCH /api/projects/:id` altera só os campos enviados: campo omitido é mantido, `description: null` limpa a descrição, `name` enviado segue validado (RN04) e corpo sem nenhum campo → 400.

**Motivo**: a primeira versão usava PUT, em que omitir `description` a apagava silenciosamente — um bug de cliente poderia perder dados sem aviso. Levantado em code review (#30) e trocado antes de o frontend existir, quando o custo era só do backend. O PATCH também atende a Fase 4, em que renomear o projeto pelo editor não deve exigir reenviar a descrição. No banco, continua uma query única (`COALESCE` para o nome e uma flag para distinguir "limpar" de "não enviado" na descrição).

## Criar projeto não cria diagramas vazios (interpretação RN06 × RN10)

Os três níveis C4 coexistem **visualmente** em todo projeto, mas no banco um diagrama só é persistido quando tem conteúdo — no primeiro salvamento daquele nível.

**Motivo**: a RN06 prevê um diagrama por nível, e a RN10 exige ao menos um elemento para salvar um diagrama. Criar os três diagramas vazios junto com o projeto violaria a RN10. A interpretação foi registrada como nota no próprio RFC (§2.5.2, PR #31), para não haver contradição aparente na documentação oficial.

## Reenvio do e-mail de verificação reaproveita o token enquanto ele é válido

`POST /api/auth/resend-verification` responde sempre com a mesma mensagem (anti-enumeração) e, para conta pendente, **reenvia o mesmo link enquanto o token for válido**; um token novo só é gerado se o anterior tiver vencido. O intervalo mínimo de 1 minuto entre envios usa a coluna `verification_sent_at`, gravada no cadastro e em cada reenvio. Tudo acontece num único UPDATE condicional, que devolve o token a enviar.

**Motivo**: a primeira versão gerava um token novo a cada reenvio. Como o endpoint é público, qualquer pessoa que soubesse o e-mail de um cadastro pendente podia invalidar o link que a vítima já tinha recebido (apontado em code review, #34). Reaproveitar o token elimina isso, mas a expiração deixa de mudar a cada envio, então o intervalo mínimo precisou de uma coluna própria. A checagem do intervalo fica no `WHERE` do UPDATE — e não em JavaScript antes dele — porque duas requisições simultâneas passariam juntas pela checagem (também apontado em review): com a condição na query, o Postgres trava a linha, a segunda requisição reavalia o `WHERE` depois da primeira e só uma reenvia. Coberto por teste de integração com chamadas em paralelo.

## Sessão no frontend: expiração lida no cliente, token fora das rotas públicas e id de projeto validado

Três proteções complementares no cliente, sem substituir as validações do servidor:
- `hasActiveSession()` lê o `exp` do JWT para decidir as rotas (`ProtectedRoute`, `PublicOnlyRoute`, Home). Token vencido leva direto ao login com o aviso de sessão expirada, sem mostrar a tela protegida antes do 401.
- O interceptor **não envia o token nas rotas `/auth/*`**, que são públicas. As rotas protegidas continuam recebendo o token mesmo vencido, porque é o 401 delas que dispara o fluxo de sessão expirada.
- O `id` de projeto só entra na URL se tiver formato UUID (e ainda é codificado). Um valor como `../auth/x` é recusado antes de qualquer requisição e exibido como "Projeto não encontrado.".

**Motivo**: a assinatura do JWT só pode ser validada no servidor — o cliente lê o `exp` apenas para a navegação não depender de um 401 (review do #35). Mandar credencial vencida para rotas públicas não tem utilidade e confundia o tratamento de erros. A validação do id fechou um apontamento de segurança do SonarCloud (*API traversal* / *client-side request forgery*): sem ela, um id manipulado poderia trocar o endpoint chamado usando o token do usuário.

## Hospedagem na Azure com imagem Docker única, em vez de GitHub Pages + Railway

Um único container no Azure App Service: a API Express serve também o frontend compilado, no mesmo endereço. Banco no Azure Database for PostgreSQL. A imagem vai para o GitHub Container Registry e o Web App é atualizado por OIDC, sem senha guardada e sem FTP ou SSH. Passo a passo no [Guia de Deploy](Guia-de-Deploy).

**Motivo**: as regras da disciplina vedam plataformas como o GitHub Pages e desaconselham PaaS como o Railway. A mesma origem dispensa CORS em produção, e a assinatura Azure for Students cobre os recursos. A publicação confere a versão nova em `/api/health` e reverte sozinha se ela não subir.

## Sem Terraform: configuração da Azure em script `az` versionado

O ambiente é configurado por `infra/azure/configurar.sh`, que pode ser executado de novo sem efeito colateral. Os recursos foram criados uma vez no portal.

**Motivo**: o estado remoto do Terraform exigiria uma Storage Account, um recurso a mais na assinatura. O script mantém a configuração versionada e repetível, com custo adicional zero. Trade-off aceito: a criação inicial dos recursos fica de fora.

## Monitoramento com New Relic, não Application Insights

Agente `newrelic` no backend, ligado só se houver `NEW_RELIC_LICENSE_KEY`.

**Motivo**: o plano gratuito fica fora da Azure e não consome créditos. Um teste de regressão no pipeline cobre o bug que derrubou a produção: agente do New Relic + requisição HTTP de saída abortavam o processo no Node 24.15 (corrigido fixando o Node 24.22).

## Motor de validação C4 com três gravidades, e só o erro novo bloqueia o salvamento

`c4.validation.js` devolve **erros** (elemento fora do nível, RN08; mais de uma relação entre o mesmo par, em qualquer sentido), **avisos** (coerência do modelo, no nível e entre níveis) e **dicas** (descrição e tecnologia que faltam). O salvamento recusa só erros que ainda não estavam salvos.

**Motivo**: a RN11 pede sinalizar sem bloquear a edição, então só o que não pode existir bloqueia. Bloquear todo erro travaria para sempre o salvamento automático de um diagrama salvo antes de uma regra existir (apontado em code review, #53). Comparar com a versão salva resolve isso: o erro antigo continua aparecendo no painel até ser corrigido.

## Validação no backend a cada mudança de conteúdo, com debounce

O editor chama `POST /diagrams/:level/validate` cerca de 0,4 s depois de uma mudança, sem gravar nada. Mover ou selecionar elementos não dispara validação, e uma resposta antiga que chegue depois de uma mais nova é descartada.

**Motivo**: manter as regras num lugar só evita duas implementações divergentes, e a validação entre níveis precisa dos outros níveis salvos. O debounce atende o RNF03 (até 1 s) sem uma requisição por tecla.

## Documento do diagrama no editor: histórico por nível e salvamento automático

Cada nível tem seu documento `jsonb`, o próprio histórico de desfazer (fotos do documento, até 50 passos) e salvamento automático 2 s depois da última edição. Só um salvamento roda por vez, e os níveis que falharem voltam para a fila.

**Motivo**: guardar o documento inteiro a cada passo é simples e cobre qualquer edição sem uma operação inversa para cada ação. Salvar em paralelo o mesmo nível poderia gravar a versão antiga por cima da nova, se as respostas chegassem fora de ordem.

## Foco do nível: um elemento detalhado por nível, guardado pelo id (RF22, PR #70)

O nível de Containers detalha um Sistema de Software do Contexto, e o de Componentes detalha um Container. O documento do nível guarda `scope: { nodeId }`. Sem foco escolhido, vale o único candidato do nível de cima; com mais de um, o editor pede a escolha. A fronteira tracejada é desenhada automaticamente em volta dos elementos de dentro.

**Motivo**: segue o C4 e a RN06 (um diagrama por nível). Pelo id, renomear o sistema não quebra a ligação. A fronteira automática ensina a notação sem exigir que o usuário a desenhe. Limite aceito: o foco de um nível ainda vazio fica só na memória do editor até o primeiro elemento, porque nível vazio não é gravado (RN10).

## IA: Haiku em todo pedido, conferência pelo motor do RF17 e Opus só quando preciso (RF16, PR #66)

Cada pedido vai ao Claude Haiku. O motor do RF17 confere cada sugestão numa cópia em memória do diagrama e descarta as inválidas. Resposta fraca escala uma única vez para o Claude Opus, que também atende a "Análise aprofundada". As sugestões são sempre pedidas pelo usuário e nunca aplicadas no diagrama.

**Motivo**: "Haiku gera, Opus revisa" custaria quase o mesmo que usar só o Opus. Com o motor como revisor gratuito, o modelo caro só entra quando há sinal de que é preciso. Não aplicar as sugestões é uma decisão didática: a IA orienta, e quem constrói é o usuário (RN12). A Anthropic substituiu a Gemini prevista na proposta porque as respostas em JSON com formato garantido permitem essa conferência. Os limiares ainda serão calibrados com diagramas reais, quando houver créditos.

## Limites da IA reservados antes da chamada, sob uma trava única (RF16, PR #66)

`aiUsage.repository.reserve` confere o limite do usuário e o teto do sistema e grava o pedido na mesma transação, sob um `pg_advisory_xact_lock`, já com o custo máximo estimado. Depois, a API informa o custo real, que substitui a estimativa. Se a IA estiver indisponível, a reserva é desfeita.

**Motivo**: conferir antes e gravar depois deixava passar 30 pedidos simultâneos com limite de 20 (reproduzido em code review, #66). A trava é única, e não por usuário, porque o teto de gasto é do sistema inteiro. A transação é curta e não espera a IA. Os pedidos em andamento já contam no teto, então ele não é furado enquanto as respostas não chegam.

## Exportar e importar em `.json`, sem o formato `.c4` (RF21, PR #69)

O projeto é exportado num arquivo `.json`, e importar sempre cria um projeto novo, numa transação única e com a mesma validação do salvamento. O projeto de exemplo (RF15) é a importação de um arquivo que vem com o sistema.

**Motivo**: um `.c4` textual seria o caminho canvas → texto como formato de arquivo, sem ganho sobre o `.json` para versionar. Reaproveitar a importação no exemplo evita um segundo caminho de criação, e um teste no backend garante que o exemplo passa no motor sem nenhum aviso.

## Imagem exportada no navegador, com as bibliotecas carregadas sob demanda (RF18, PR #71)

`html-to-image` captura o canvas, um `<canvas>` acrescenta título e legenda, e `jsPDF` gera o PDF. As duas bibliotecas só são carregadas ao exportar. Durante a captura, classes CSS temporárias escondem os marcadores de validação e a seleção e, no fundo claro, escurecem as relações.

**Motivo**: no navegador não há custo de servidor, e a imagem sai igual ao que se vê. Carregar sob demanda evita 130 KB (gzip) a mais no pacote de todo mundo, medidos em code review. As classes temporárias não mudam o estado do editor: o elemento continua selecionado depois de exportar.

## Modo textual: gera o texto ao abrir, aplicar adiciona e atualiza, nunca exclui (RF19, PR #72)

O painel abre com o nível em texto, numa sintaxe inspirada no C4-PlantUML. Aplicar adiciona o que é novo e atualiza o que mudou; com erro em qualquer linha, nada é aplicado. Apagar uma linha não exclui o elemento. Não há sincronização contínua (RFC 2.6).

**Motivo**: partir do que já existe é mais útil que um editor em branco. Como uma linha apagada pode ser descuido, excluir continua sendo uma ação explícita no canvas. Aceitar também os nomes do C4-PlantUML permite colar trechos prontos.

## Concorrência otimista nos diagramas: versão por nível e `If-Match` (RNF08, issue #74, PR #76)

Cada nível guarda uma coluna `version`. Ao salvar, a aba envia a versão que conhece em `If-Match`, ou `If-None-Match: *` quando o nível ainda não existe. O servidor só grava se a versão for a atual, numa única instrução `UPDATE ... WHERE version = $n`. Se não for, responde 412 com a versão atual, e o editor pergunta o que fica: **Carregar a versão salva** ou **Manter a minha**, que grava por cima de propósito. Enquanto o usuário não escolhe, só o nível em conflito para de salvar.

**Motivo**: com o projeto aberto em duas abas, a aba desatualizada apagava o que a outra tinha salvo, e as duas mostravam "salvo" (#74). Uma trava pessimista exigiria liberar a trava quando a aba fecha, o que o navegador não garante. Os cabeçalhos HTTP padrão evitam um protocolo próprio. Não há junção automática das duas versões, porque edição colaborativa está fora do escopo (RFC 2.6).

## Trava do canvas no hook do editor, e não nos componentes (issue #75, PR #77)

O estado "travado" fica no `useDiagramEditor`. A guarda está nos quatro pontos por onde toda alteração passa: `editActive` (paleta, conexões, modal, colar e excluir), `setScope`, `travel` (desfazer e refazer) e `updateActive` (mudanças do React Flow). Mover a visão, zoom, trocar de nível, exportar e pedir sugestões continuam liberados.

**Motivo**: a trava ficava só no canvas, e a paleta ainda adicionava elementos que eram salvos (#75). Guardar os pontos de entrada do documento, e não cada botão, faz um caminho novo de edição já nascer bloqueado.

## Um elemento detalhado por nível; vários ficam como trabalho futuro (RF22, PR #79)

Cada nível detalha um elemento do nível de cima por vez: o de Containers, um sistema; o de Componentes, um container. A escolha é feita no modal do elemento, que explica a troca de foco.

**Motivo**: segue a prática do C4, em que só se detalha o que agrega valor. Um diagrama por elemento detalhado mudaria o modelo de dados, o salvamento, a validação entre níveis, a exportação, a IA e o modo textual. Ficou registrado no RFC como trabalho futuro.

## Link de visualização com código próprio, revogável e com login (RF24, PR #80)

O projeto ganha a coluna `share_token`: um código de 24 bytes aleatórios (32 caracteres em base64url), separado do id e nulo quando não há link. `GET /api/shared/:código` exige login e devolve só nome, descrição, nome do dono, data da última alteração e diagramas, sem ids nem e-mail. Gerar um link novo troca o código, e revogar o apaga. Criar ou trocar o link não altera a data da última alteração. Gerar novo e revogar pedem confirmação, porque quem já recebeu o link perde o acesso.

**Motivo**: o código separado permite revogar sem mexer no projeto e não expõe o id usado nas rotas de edição. Exigir login foi pedido do professor avaliador e mantém os diagramas fora de buscadores. O diagrama é sempre a versão salva mais recente, e a data mostra se mudou depois de uma entrega. Um código fora do formato é recusado antes de chegar ao banco.

## Caminho de volta depois do login guardado no navegador por 24 h (RF24, PR #80)

Quem abre um link sem estar logado vai ao login, e a origem fica no `localStorage` com a hora em que foi guardada. Ela atravessa o cadastro e a aba nova que o e-mail de confirmação abre, vale por 24 horas (o prazo do link de confirmação) e é usada uma vez só. Abrir o login direto, sem vir de um link, e sair da conta a apagam. Só caminhos do próprio site são aceitos.

**Motivo**: o estado da rota se perde no cadastro e na troca de aba, e quem chegava por um link e precisava se cadastrar caía na lista de projetos (review da #80). Apagar a origem no login sem origem e ao sair evita que quem desistiu do link, ou outra pessoa no mesmo navegador, seja levada a um link antigo (review da #80). Aceitar só caminhos internos evita o redirecionamento aberto.

## E-mail confirmado no login atrás de uma variável, e e-mails em HTML com versão em texto (PR #80)

Com `REQUIRE_EMAIL_VERIFICATION=true`, o login com a senha certa e o e-mail sem confirmação responde 403 com um código próprio, e a tela oferece reenviar o link. Com a senha errada, a resposta continua genérica. Os e-mails usam um modelo único (`emailTemplate.js`): tabelas e estilos em cada elemento, botão e um link alternativo que mostra só o endereço, sem o token, mais uma versão em texto puro.

**Motivo**: exigir a confirmação antes de o domínio do Resend estar verificado deixaria todos sem entrar, porque o Resend só entregava ao dono da conta. A variável deixou a regra pronta no código e ligada só depois de o e-mail chegar a terceiros. Clientes de e-mail ignoram CSS externo, e a versão em texto ajuda a não cair no spam.

## Domínio próprio e remetente por variáveis do repositório, não no código (PR #80)

`APP_URL`, `EMAIL_FROM` e `REQUIRE_EMAIL_VERIFICATION` são variáveis do repositório lidas pelo workflow de deploy, cada uma com o valor anterior como padrão. O e-mail sai do subdomínio `mail.c4diagrams.com.br`, verificado no Resend.

**Motivo**: o domínio, o certificado e a verificação do Resend dependem de DNS e levam horas. Com as variáveis, cada parte foi ligada quando ficou pronta, sem PR nem mudança de código. O subdomínio separa a reputação de envio do domínio principal.
