# Guia: Testes e Qualidade

Como o C4Diagrams é testado, como rodar os testes e ler a cobertura, e o que cada PR precisa passar antes do merge.

## Números atuais

| | Backend | Frontend |
|---|---|---|
| Ferramenta | Jest + supertest | Vitest + Testing Library |
| Arquivos de teste | 34 | 61 |
| Testes | 499 | 722 |
| Cobertura (instruções) | 99,4% | 97,9% |
| Meta da disciplina | 75% | 25% |

O desenvolvimento seguiu **TDD**: cada mudança começou por um teste que falhava (RED), depois o código que o fazia passar (GREEN). As descrições das PRs registram essa sequência.

## Estratégia por camada (backend)

| Camada | Pasta | Usa mock? | O que prova |
|---|---|---|---|
| Repositories | [`tests/repositories/`](../tree/main/backend/tests/repositories) | **Não**: roda contra um PostgreSQL de verdade | Que o SQL funciona: o `WHERE user_id`, o que volta no `RETURNING`, transações, a trava da IA |
| Services | [`tests/services/`](../tree/main/backend/tests/services) | Sim: repositories, bcrypt, e-mail, provedor de IA | As regras de negócio, isoladas e rápidas, incluindo casos difíceis de reproduzir (token vencido, IA fora do ar) |
| Rotas | [`tests/routes/`](../tree/main/backend/tests/routes) | Só o envio de e-mail | O comportamento HTTP de ponta a ponta: status, corpo e o caminho inteiro até o banco |
| Middlewares e config | [`tests/middlewares/`](../tree/main/backend/tests/middlewares), [`tests/config/`](../tree/main/backend/tests/config) | Conforme o caso | Autenticação, tradução de erros, SSL do banco, modo da IA |

**Por que o repository não usa mock:** mockar o banco num teste de SQL testaria o mock. Um parâmetro trocado ou um `WHERE user_id` esquecido só aparecem contra um PostgreSQL real.

**Como um teste não atrapalha o outro:** cada arquivo cria os próprios usuários, com e-mails exclusivos (por exemplo, `owner.project.repository@example.com`), e apaga **só esses** no `afterEach`/`afterAll`. Projetos e diagramas saem em cascata. Assim, os testes podem rodar no mesmo banco do desenvolvimento local.

**Exemplo para ler:** [`tests/routes/auth.routes.test.js`](../blob/main/backend/tests/routes/auth.routes.test.js), no teste "deve bloquear a conta após 10 tentativas incorretas e retornar 423". Ele faz 10 logins errados pela API e confere que o 11º, mesmo com a senha certa, recebe 423.

## Frontend

- Os testes ficam ao lado de cada componente, hook ou página (`ProjectCard.test.jsx` junto de `ProjectCard.jsx`).
- O componente é renderizado e os elementos são procurados **como o usuário os vê**, pelo papel e pelo nome (`getByRole('button', { name: 'Criar' })`). As interações usam `userEvent`.
- A API é mockada com `vi.mock`. A sessão usa um JWT de teste com payload real ([`src/test/fakeJwt.js`](../blob/main/frontend/src/test/fakeJwt.js)).

## Como rodar

```bash
# Backend (precisa do PostgreSQL local e do .env; ver o Guia de Setup)
cd backend
npm test                          # todos
npx jest tests/services/c4.validation.test.js   # um arquivo
npm run test:coverage             # com cobertura

# Frontend
cd frontend
npm test                          # modo observação
npx vitest run src/services/session.test.js     # um arquivo
npm run test:coverage             # com cobertura
npm run lint
```

O relatório de cobertura em HTML fica em `coverage/lcov-report/index.html`, nas duas pastas. Nele:
- **Statements:** instruções executadas.
- **Branches:** os dois lados de cada `if` ou `?:`.
- Linha vermelha nunca rodou num teste; o marcador amarelo indica um lado de `if` nunca testado.

> No Windows, rode o Vitest pelo PowerShell ou por um terminal aberto em `C:\...`. Pelo Git Bash com o caminho em minúsculas (`c:/...`), o Vitest pode carregar o mesmo módulo duas vezes e falhar com "Cannot read properties of undefined (reading 'config')".

## O que uma PR precisa passar

Cada PR para a `main` dispara, conforme as pastas alteradas:

| Workflow | Etapas |
|---|---|
| [Backend CI](../blob/main/.github/workflows/backend-ci.yml) | `npm ci` → migrações num PostgreSQL de serviço → testes com cobertura → sobe o servidor e confere o `/api/health` → SonarCloud |
| [Frontend CI](../blob/main/.github/workflows/frontend-ci.yml) | `npm ci` → lint (oxlint) → testes com cobertura → build de produção → SonarCloud |
| [Docker Image](../blob/main/.github/workflows/docker-image.yml) | Monta a imagem de produção → teste de fumaça (health e página) → teste de regressão do New Relic com uma requisição de saída |

Além dos checks, a `main` exige PR com **uma aprovação** e **conversas resolvidas**, e aceita só *squash merge* ([Guia de Contribuição](Guia-de-Contribuicao)).

## SonarCloud

O frontend e o backend são analisados como dois projetos separados. A cada PR, o SonarCloud comenta o *quality gate*: cobertura do código novo (mínimo de 80%), duplicação e notas de confiabilidade, segurança e manutenção. Os alertas abertos ficam no painel de cada projeto e somem quando a correção chega à `main`.

Exemplos de alertas corrigidos: complexidade cognitiva no modo textual e na conferência das sugestões da IA (#83, #84) e *Browser Storage Poisoning* na gravação da sessão (#83).

## Ao mudar uma regra

Mude a regra e rode o teste da camada: ele deve falhar e mostrar o que mudou. Por exemplo, trocar `MAX_FAILED_ATTEMPTS` de 10 para 5 em [`passwordAttempts.js`](../blob/main/backend/src/services/passwordAttempts.js) faz o teste de bloqueio de `auth.routes.test.js` falhar. Ajuste o teste para a regra nova **antes** de mudar o código.
