# Guia: Segurança

Como o C4Diagrams protege contas e dados, organizado pelas categorias do OWASP Top 10 tratadas no [RFC, capítulo 6](../blob/main/RFC/capitulo-6/6.1-seguranca-e-privacidade.md).

## Autenticação

| Item | Como funciona | Onde |
|---|---|---|
| Senhas | Só o hash **bcrypt** (custo 10, com salt próprio em cada hash). Política: 8 ou mais caracteres, com minúscula, maiúscula e símbolo | [`user.service.js`](../blob/main/backend/src/services/user.service.js) |
| Login | Mesma resposta para e-mail inexistente e senha errada ("E-mail ou senha inválidos"), para não revelar quais e-mails têm conta | [`auth.service.js`](../blob/main/backend/src/services/auth.service.js) |
| Bloqueio por tentativas | 10 senhas erradas bloqueiam a conta por 5 minutos (resposta 423). O contador vale também para excluir a conta, que pede a senha | [`passwordAttempts.js`](../blob/main/backend/src/services/passwordAttempts.js) |
| E-mail confirmado | Com `REQUIRE_EMAIL_VERIFICATION=true` (ligado em produção), o login exige o e-mail confirmado. A checagem vem **depois** da senha: quem erra a senha não descobre se a conta existe | `auth.service.js` |
| Sessão | **JWT** assinado com HS256, válido por 7 dias, com id, e-mail e nome. O servidor fixa o algoritmo ao validar, o que impede o ataque `alg: none` | [`session.service.js`](../blob/main/backend/src/services/session.service.js), [`authenticate.js`](../blob/main/backend/src/middlewares/authenticate.js) |
| Links por e-mail | Tokens de 32 bytes aleatórios. Confirmação de cadastro: 24 h, vale uma vez. Redefinição de senha: 10 minutos | `user.service.js` |
| "Esqueci a senha" e "Reenviar" | Resposta genérica, exista ou não a conta | [`auth.controller.js`](../blob/main/backend/src/controllers/auth.controller.js) |

**Trade-off assumido:** o cadastro avisa quando o e-mail já tem conta (409), porque a pessoa precisa saber que já se cadastrou. O risco de alguém descobrir e-mails cadastrados é mitigado pelo bloqueio por tentativas.

## Autorização e isolamento entre usuários (RNF05)

- `router.use(authenticate)` protege todas as rotas privadas. Sem token válido, a resposta é **401**.
- O id do usuário vem **sempre do token** (`req.user.id`), nunca do corpo ou da URL. O controller lê do corpo só os campos permitidos, o que evita *mass assignment*.
- Todo repository filtra por dono: `WHERE id = $1 AND user_id = $2` ([`project.repository.js`](../blob/main/backend/src/repositories/project.repository.js)).
- Projeto de outra pessoa, inexistente ou com id fora do formato UUID recebe o **mesmo 404**. Um 403 confirmaria que o projeto existe. O acesso negado é registrado no log sem revelar o motivo.
- **Link de visualização (RF24):** 24 bytes aleatórios, separados do id do projeto. Exige login, só lê, e o dono pode trocar ou revogar o link a qualquer momento.

## Injeção e XSS

- **SQL injection:** toda consulta usa parâmetros (`$1`, `$2`…). Nenhum texto do usuário é concatenado no SQL.
- **XSS:** o React escapa todo texto exibido, e não há `dangerouslySetInnerHTML` no frontend. O `helmet` envia os cabeçalhos de segurança, como a política de conteúdo e o `X-Content-Type-Options` ([`createApp.js`](../blob/main/backend/src/createApp.js)).
- **Log injection:** valores vindos da requisição entram no log só com caracteres permitidos (`toLogSafe`, em [`errorHandler.js`](../blob/main/backend/src/middlewares/errorHandler.js)).
- **Redirecionamento aberto:** o caminho de volta depois do login só aceita endereços do próprio site (`isSafeReturnPath`, em [`session.js`](../blob/main/frontend/src/services/session.js)).
- **Tamanho das requisições:** corpo de até 1 MB (3 MB na importação de projeto); acima disso, 413.

## O que fica no navegador

- Só o **token**, no `localStorage`. Nome e e-mail exibidos no cabeçalho são lidos do próprio token (PR #83), e o token é conferido antes de ser gravado.
- **Risco conhecido:** um script malicioso na página conseguiria ler o token. A mitigação é não haver ponto de injeção de script (seção acima). A alternativa mais forte seria um cookie `httpOnly`, registrada como evolução em [Decisões de Arquitetura](Decisoes-de-Arquitetura).
- **Sem refresh token:** decisão do MVP; depois de 7 dias, a pessoa entra de novo.

## Dados e infraestrutura

- **Em trânsito:** HTTPS no domínio (certificado gerenciado pela Azure) e TLS entre a aplicação e o banco (`DATABASE_SSL=true`, com o certificado validado).
- **Em repouso (RNF06):** criptografia AES-256 do Azure Database for PostgreSQL.
- **Segredos:** nunca no código. Ficam em GitHub Secrets e são copiados pelo pipeline para as configurações do App Service, sem aparecer nos logs. O login do pipeline na Azure usa **OIDC**, sem senha guardada ([Guia de Deploy](Guia-de-Deploy)).
- **Respostas da API:** nunca trazem `password_hash`, tokens internos nem `user_id`.
- **Logs:** o token nunca é registrado.
- **LGPD:** a pessoa pode excluir a própria conta, e projetos e diagramas saem junto ([RFC 6.4](../blob/main/RFC/capitulo-6/6.1-seguranca-e-privacidade.md#64-privacidade-e-lgpd)).

## Análise contínua

O SonarCloud analisa cada PR, incluindo regras de segurança. A PR #83 corrigiu um alerta de *Browser Storage Poisoning*: a verificação de e-mail gravava no navegador dados da resposta sem conferir.

## Melhorias possíveis

- Limite de requisições por IP no login (`express-rate-limit`), somando-se ao bloqueio por conta.
- Sessão em cookie `httpOnly` com refresh token.
