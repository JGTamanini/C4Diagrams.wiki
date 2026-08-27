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