# Arquitetura

Visão geral de como o C4Diagrams é construído: os diagramas C4 do próprio sistema, o caminho de uma requisição e onde fica cada parte no código. O detalhamento completo está no [RFC, capítulo 5](../tree/main/RFC/capitulo-5).

Os três diagramas abaixo foram **desenhados no próprio C4Diagrams** e exportados pela função de exportar imagem (RF18). O arquivo do modelo está em [`RFC/assets/c4diagram-modelo.json`](../blob/main/RFC/assets/c4diagram-modelo.json): importe-o no app (Projetos → Importar) para abri-lo no editor.

## Nível 1: Contexto

Quem usa o sistema e com quais sistemas externos ele conversa.

![Diagrama de Contexto do C4Diagrams](https://raw.githubusercontent.com/JGTamanini/C4Diagrams/main/RFC/assets/figura-7-diagrama-contexto.png)

- **Usuário:** estudante ou desenvolvedor que modela arquiteturas no padrão C4.
- **Anthropic Claude API:** gera as sugestões do assistente de IA ([Assistência por IA](Guia-Assistencia-IA)).
- **Resend:** entrega os e-mails de confirmação de cadastro e de redefinição de senha.

## Nível 2: Containers

![Diagrama de Containers do C4Diagrams](https://raw.githubusercontent.com/JGTamanini/C4Diagrams/main/RFC/assets/figura-8-diagrama-containers.png)

| Container | Tecnologia | Responsabilidade |
|---|---|---|
| Frontend | React, Vite, React Flow (`@xyflow/react`) | Editor de diagramas (SPA). Compilado e servido pela própria API, no mesmo endereço |
| Backend API | Node.js, Express | API REST: contas, projetos, diagramas, validação C4, IA e link de visualização |
| Banco de Dados | PostgreSQL | Usuários, projetos e diagramas (cada nível é um documento `jsonb`) |

Em produção, frontend e API são **uma única imagem Docker** no Azure App Service. Por isso não há CORS entre eles: o navegador fala sempre com o mesmo endereço ([Guia de Deploy](Guia-de-Deploy)).

## Nível 3: Componentes (Backend API)

![Diagrama de Componentes do C4Diagrams](https://raw.githubusercontent.com/JGTamanini/C4Diagrams/main/RFC/assets/figura-9-diagrama-componentes.png)

## O caminho de uma requisição

Toda rota do backend passa pelas mesmas camadas, cada uma com uma responsabilidade só:

```
Navegador ─► routes ─► middleware authenticate ─► controller ─► service ─► repository ─► PostgreSQL
                                                                   │
                                     erros lançados ◄──────────────┘
                                          │
                                          ▼
                                    errorHandler (classe de erro → status HTTP)
```

| Camada | Pasta | O que faz | Exemplo |
|---|---|---|---|
| Montagem | [`createApp.js`](../blob/main/backend/src/createApp.js) | Registra segurança (`helmet`), CORS, parser de JSON, as rotas e, por último, o `errorHandler`. A ordem importa | — |
| Rotas | [`routes/`](../tree/main/backend/src/routes) | Liga método e caminho ao controller; `router.use(authenticate)` protege o router inteiro | `projectRoutes.js` |
| Autenticação | [`middlewares/authenticate.js`](../blob/main/backend/src/middlewares/authenticate.js) | Valida o JWT (algoritmo fixo em HS256) e preenche `req.user` a partir do token | — |
| Controller | [`controllers/`](../tree/main/backend/src/controllers) | Só traduz HTTP: lê do corpo apenas os campos permitidos, chama o service e responde. `asyncHandler` repassa erros | `project.controller.js` |
| Service | [`services/`](../tree/main/backend/src/services) | Regras de negócio e validações; lança erros de domínio | `project.service.js`, `diagram.service.js` |
| Repository | [`repositories/`](../tree/main/backend/src/repositories) | SQL **parametrizado** (`$1`, `$2`), sempre com `WHERE user_id` | `project.repository.js` |
| Erros | [`errors/`](../tree/main/backend/src/errors) e [`middlewares/errorHandler.js`](../blob/main/backend/src/middlewares/errorHandler.js) | Cada classe de erro vira um status (400, 401, 403, 404, 409, 412, 423, 429, 502, 503); erro desconhecido vira 500 genérico | — |
| Domínio | [`domain/c4.js`](../blob/main/backend/src/domain/c4.js) | Vocabulário do C4: níveis, tipos de elemento e quais tipos cabem em cada nível | `LEVEL_ELEMENTS` |

### Mapa da API

| Área | Prefixo | Login? | Rotas |
|---|---|---|---|
| Saúde | `/api/health` | Não | `GET`: versão (commit) e estado do banco; usado pelo deploy |
| Autenticação | `/api/auth` | Não | cadastro, login, verificação de e-mail, reenvio, esqueci a senha, redefinir |
| Conta | `/api/users` | Sim | `DELETE /me`: exclui a conta, pedindo a senha |
| Projetos | `/api/projects` | Sim | CRUD, `POST /import`, e `GET/POST/DELETE /:id/share` (link de visualização) |
| Diagramas | `/api/projects/:projectId/diagrams` | Sim | `GET /`, `PUT /:level` (salvar), `POST /:level/validate`, `POST /:level/suggestions` (IA) |
| IA | `/api/ai` | Sim | `GET /status`: modo e pedidos restantes no dia |
| Compartilhado | `/api/shared` | Sim | `GET /:token`: abre o projeto em modo só leitura |

## Frontend

| Pasta | O que tem |
|---|---|
| [`pages/`](../tree/main/frontend/src/pages) | Uma pasta por tela: Home, Login, Register, Dashboard, ProjectPage (editor), SharedProject (visualização) etc. |
| [`components/`](../tree/main/frontend/src/components) | Peças da interface: `DiagramCanvas`, `ElementPalette`, `ValidationPanel`, `AiSuggestions`, `TextModePanel`… |
| [`hooks/`](../tree/main/frontend/src/hooks) | Estado do editor: `useDiagramEditor` (edição, desfazer e salvamento automático), `useDiagramValidation`, `useAiSuggestions` |
| [`services/`](../tree/main/frontend/src/services) | Comunicação com a API (`api.js`, uma instância do axios com o token), sessão, modo textual, exportação |
| [`constants/c4Notation.js`](../blob/main/frontend/src/constants/c4Notation.js) | A mesma tabela de elementos por nível do backend, para a paleta e as conexões |

## Dados

```
users 1 ──── N projects 1 ──── N diagrams (um por nível: context, container, component)
                                  └─ data jsonb: { nodes: [...], edges: [...] }, version
users 1 ──── N ai_usage (pedidos e custo da IA por dia)
```

- **Chaves:** UUID em todas as tabelas.
- **Cascata:** excluir um usuário apaga os projetos dele, e excluir um projeto apaga os diagramas (RN05).
- **Nível vazio não existe no banco (RN10):** esvaziar o canvas apaga o registro do nível.
- **`version`:** contador por nível, usado para que duas abas não sobrescrevam o trabalho uma da outra (concorrência otimista, resposta 412).
- **Migrações:** em [`backend/migrations/`](../tree/main/backend/migrations), com `node-pg-migrate`. Rodam sozinhas ao subir o container em produção (`npm run start:prod`).

O modelo completo, com o DER, está no [RFC 5.2](../blob/main/RFC/capitulo-5/5.2-modelo-de-dados.md).

## Infraestrutura

| Peça | Serviço |
|---|---|
| Aplicação | Azure App Service B1 (container Linux), imagem no GitHub Container Registry |
| Banco | Azure Database for PostgreSQL (B1ms), com criptografia em repouso e TLS |
| Domínio | `c4diagrams.com.br`, com certificado gerenciado pela Azure |
| E-mail | Resend, no subdomínio `mail.c4diagrams.com.br` |
| IA | Anthropic (Claude Haiku e Claude Opus) |
| Monitoramento | New Relic |
| CI/CD | GitHub Actions, com login na Azure por OIDC |

Como tudo isso é publicado e operado está no [Guia de Deploy](Guia-de-Deploy). O porquê de cada escolha está em [Decisões de Arquitetura](Decisoes-de-Arquitetura).
