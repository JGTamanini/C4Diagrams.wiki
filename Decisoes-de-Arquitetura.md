# Decisões de Arquitetura

Registro leve de decisões técnicas tomadas durante a implementação, com o motivo por trás de cada uma. Não é um ADR formal completo — só o suficiente pra quem revisar o código (ou o próprio autor, meses depois) entender o "porquê" sem precisar perguntar.

## Repositório dividido em `frontend/` e `backend/`, sem monorepo tooling

Sem workspaces do npm, lerna ou nx. Cada pasta tem seu próprio `package.json` independente.

**Motivo**: frontend e backend têm deploys completamente separados (GitHub Pages vs Railway), e o projeto é desenvolvimento solo — a complexidade adicional de uma ferramenta de monorepo não se paga aqui.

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
