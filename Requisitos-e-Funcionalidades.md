# Requisitos e Funcionalidades

O que o C4Diagrams faz, onde cada requisito foi implementado e como foi verificado. A definição completa de cada requisito está no RFC: [funcionais (2.3)](../blob/main/RFC/capitulo-2/2.3-requisitos-funcionais.md), [não funcionais (2.4)](../blob/main/RFC/capitulo-2/2.4-requisitos-nao-funcionais.md) e [regras de negócio (2.5)](../blob/main/RFC/capitulo-2/2.5-regras-de-negocio.md).

## Os três fluxos de negócio completos

| Fluxo | Passos | Requisitos |
|---|---|---|
| **1. Conta** | Cadastrar → confirmar o e-mail pelo link → entrar → recuperar a senha → excluir a conta | RF01, RF02, RF03 |
| **2. Modelagem** | Criar um projeto → desenhar nos três níveis com validação em tempo real → salvamento automático → exportar a imagem ou o arquivo `.json` | RF04–RF14, RF17–RF19, RF21–RF23 |
| **3. Assistência e compartilhamento** | Pedir sugestões à IA → aplicar no canvas as que fizerem sentido (o item é marcado como feito) → gerar o link de visualização → outra pessoa abre o projeto em modo só leitura | RF15, RF16, RF24 |

O passo a passo de cada um, como o usuário faz no app, está em [Casos de Uso](Casos-de-Uso).

## Requisitos funcionais

Todos os RFs do MVP estão implementados e em produção.

| RF | Requisito | PRs | Onde está no código |
|---|---|---|---|
| RF01 | Cadastro, com confirmação de e-mail | #23, #24, #26, #34, #60 | `backend/src/services/user.service.js`, `frontend/src/pages/Register` e `VerifyEmail` |
| RF02 | Login | #25, #29 | `backend/src/services/auth.service.js`, `middlewares/authenticate.js`, `frontend/src/pages/Login` |
| RF03 | Recuperação de senha | #27 | `user.service.js` (`requestPasswordReset`, `resetPassword`), `pages/ForgotPassword` e `ResetPassword` |
| RF04–RF07 | Criar, editar, excluir e listar projetos | #30, #36, #37 | `backend/src/services/project.service.js`, `frontend/src/pages/Dashboard` |
| RF08–RF11 | Elementos, conexões, arrastar e soltar, organização no canvas | #38, #39, #40, #51, #57, #58 | `backend/src/services/diagram.service.js`, `frontend/src/hooks/useDiagramEditor.js`, `components/DiagramCanvas` |
| RF12–RF13 | Três níveis C4 e navegação entre eles | #38, #39 | `components/LevelTabs`, `domain/c4.js` (`LEVELS`) |
| RF14 | Só elementos compatíveis com o nível | #40, #53 | `domain/c4.js` (`LEVEL_ELEMENTS`), `constants/c4Notation.js`, `components/ElementPalette` |
| RF15 | Projeto de exemplo | #69 | `frontend/src/constants/exampleProject.json` |
| RF16 | Sugestões da IA | #66, #67 | `services/ai.service.js`, `ai.provider.js`, `components/AiSuggestions` ([guia](Guia-Assistencia-IA)) |
| RF17 | Validação da estrutura | #53, #61 | `services/c4.validation.js`, `components/ValidationPanel` ([guia](Guia-Validacao-C4)) |
| RF18 | Exportar imagem em PNG ou PDF | #71 | `components/ExportImageModal`, `frontend/src/services/diagramImage.js` |
| RF19 | Modo textual (texto → canvas) | #72, #83 | `frontend/src/services/textMode.js`, `components/TextModePanel` |
| RF20 | Interface intuitiva | #47–#51, #57, #64, #65 | Reforma de interface em várias PRs; a avaliação com usuários é o RNF12 |
| RF21 | Exportar e importar o projeto em `.json` | #69 | `services/projectImport.service.js`, `frontend/src/services/projectFile.js` |
| RF22 | Modal do elemento: título, descrição, relações e detalhamento | #40, #70, #79 | `components/ElementFormModal` |
| RF23 | Desfazer e refazer | #51 | `hooks/useDiagramEditor.js` |
| RF24 | Link de visualização (só leitura) | #80 | `services/projectShare.service.js`, `frontend/src/pages/SharedProject` |

## Requisitos não funcionais

| RNF | Requisito | Situação | Evidência |
|---|---|---|---|
| RNF01 | Edição abaixo de 200 ms | ✅ Atendido | [Medições](Medicoes-de-Requisitos#rnf01-operações-de-edição-abaixo-de-200-ms) |
| RNF02 | 50 elementos sem degradação | ✅ Atendido | [Medições](Medicoes-de-Requisitos#rnf02-50-elementos-sem-degradação-perceptível) |
| RNF03 | Validação em até 1 s; sugestões da IA em até 30 s | ✅ Atendido | [Medições](Medicoes-de-Requisitos#rnf03-tempo-da-validação-e-das-sugestões-da-ia) |
| RNF04 | JWT e senhas com hash e salt | ✅ Atendido | [Segurança](Guia-Seguranca) |
| RNF05 | Isolamento entre usuários | ✅ Atendido | `WHERE user_id` em todo repository; [Segurança](Guia-Seguranca) |
| RNF06 | Criptografia em repouso | ✅ Atendido | Azure Database for PostgreSQL (AES-256) |
| RNF07 | Disponibilidade de 95% | ⏳ Em medição | Depende do período em produção |
| RNF08 | Salvamento automático | ✅ Atendido | 2 s após a última edição; uma aba desatualizada não sobrescreve outra (#76) |
| RNF09 | Usuários simultâneos | ✅ Atendido | 0 falhas em 9.384 requisições em produção ([Medições](Medicoes-de-Requisitos#rnf09-usuários-simultâneos)) |
| RNF10 | Novos elementos e níveis sem reestruturar o código | ✅ Atendido | Tipos e níveis vêm de tabelas (`domain/c4.js`, `constants/c4Notation.js`) |
| RNF11 | 1280×720 em Chrome, Edge e Firefox | ✅ Atendido | [Medições](Medicoes-de-Requisitos) |
| RNF12 | Usuário sem experiência cria um diagrama básico | ⏳ Em medição | Depende do teste com usuários |
| RNF13 | Mensagens de erro claras e orientadas à ação | ✅ Atendido | `middlewares/errorHandler.js` e as classes de `errors/` |

## Regras de negócio

| RN | Regra | Onde é garantida |
|---|---|---|
| RN01, RN02 | Só usuários autenticados; cada um só acessa os próprios projetos (exceção: link de visualização) | `authenticate` em toda rota privada e `WHERE user_id` nos repositories |
| RN03 | Redefinir a senha exige o link enviado por e-mail | Token aleatório com validade de 10 minutos |
| RN04 | Projeto precisa de nome | `project.service.js` (`normalizeName`) |
| RN05 | Excluir o projeto apaga os diagramas | `ON DELETE CASCADE` no banco |
| RN06, RN07 | Um diagrama por nível do projeto | Chave única (projeto, nível) |
| RN08 | Só elementos válidos em cada nível | Paleta do editor e erro do motor de validação ao salvar |
| RN09 | Conexões só dentro do mesmo nível | Cada nível é um diagrama separado |
| RN10 | Diagrama vazio não é salvo | Esvaziar o canvas apaga o registro do nível |
| RN11 | Inconsistências sinalizadas sem bloquear a edição | Avisos do [motor de validação](Guia-Validacao-C4) nunca bloqueiam |
| RN12 | Sugestões só orientam | A IA nunca altera o diagrama: cada sugestão é um item de checklist que o próprio usuário aplica |
