# Guia de Contribuição

Fluxo de trabalho usado neste repositório, documentado pra manter consistência entre commits/PRs — inclusive pro próprio autor, que revisita o projeto depois de intervalos entre sessões de desenvolvimento.

## Branches

Branches de tópico, uma por unidade de trabalho (ex: `feature/setup-frontend-backend`, `ci/sonarcloud-integration`). Nada é commitado direto na `main`.

## Commits

- **Sempre `git add` explícito por arquivo/pasta** (ex: `git add backend/migrations/`), nunca `git add .` — evita commitar algo sem revisar o que está entrando
- **Commits atômicos**: uma unidade lógica por commit, não um commit monolítico com tudo junto. Facilita revisar e, se precisar, reverter uma parte isolada depois
- **Mensagens em inglês**, seguindo [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `ci:`, `docs:`, `refactor:`, etc.

Exemplo:
```
feat(backend): add database schema migrations for users, projects and diagrams

- Add node-pg-migrate as the migration tool
- Create users table (RF01-03 auth fields)
- Create projects table (RF04-07), cascade delete on user removal
```

## Pull Requests

- **Descrição em português** — facilita a revisão pelos colegas (Gabriel, Eric, Chawischi) e pelo professor orientador
- Segue o template do repositório: **Descrição**, **Tipo de mudança** (checklist) e **Pontos de atenção** (decisões técnicas, riscos, o que o revisor deve olhar com mais cuidado)
- PRs de infraestrutura/CI costumam incluir uma seção explícita sobre o que **não foi possível validar localmente** e só se confirma rodando de verdade no ambiente do GitHub (ex: SonarCloud Scan, que depende de token que só existe no Actions)

## Board do projeto

Issues vinculadas a uma **Milestone** (M1 a M6, refletindo as fases do cronograma do RFC) e movidas no board conforme o **Status** muda (Backlog → Todo → In Progress/Review → Done). O board tem automação nativa: PR mergeado ou issue fechada move o item pra Done automaticamente.

## Branch desatualizada / PR mostrando arquivos que não deveriam estar lá

Se um PR aparecer mostrando *todos* os arquivos como alterados (não só os que você mexeu), a branch provavelmente ficou desatualizada em relação à `main` depois de merges anteriores. Resolve com:
```bash
git checkout sua-branch
git merge main
# ou: git pull origin main
```
