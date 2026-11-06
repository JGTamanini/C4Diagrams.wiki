# Guia de Setup

Instruções pra rodar o projeto localmente. Testado em Windows com PostgreSQL 18.

## Pré-requisitos

- Node.js (versão usada no CI e na imagem de produção: 24.22)
- PostgreSQL instalado localmente (ou acesso a uma instância remota)
- pgAdmin 4 (opcional, só se preferir interface gráfica em vez de linha de comando)

## Frontend

```bash
cd frontend
npm install
npm run dev      # ambiente de desenvolvimento
npm run build    # build de produção
npm run lint      # análise estática (oxlint)
```

## Backend

```bash
cd backend
cp .env.example .env   # depois edite o .env com sua DATABASE_URL real
npm install
npm run migrate:up      # aplica o schema do banco
npm run dev              # nodemon (hot reload)
```

Teste rápido pra confirmar que subiu certo:
```bash
curl http://localhost:3000/api/health
```
Resposta esperada: `{"status":"ok","database":"connected", ...}`. Se aparecer `"database":"disconnected"`, o servidor subiu mas não conseguiu falar com o Postgres — revise a `DATABASE_URL`.

### Assistência por IA sem chave

As sugestões da IA (RF16) são opcionais. Sem `ANTHROPIC_API_KEY`, a aba Sugestões avisa que está indisponível. Para desenvolver a tela sem chamar a IA, use sugestões de exemplo:

```
AI_DEMO=true
```

Esse modo não funciona em produção, e a chave real tem prioridade sobre ele.

### Criando o banco local (via pgAdmin)

1. Conecte no servidor PostgreSQL no pgAdmin
2. Botão direito em **Databases** → **Create** → **Database...**
3. Nome: `c4diagrams_dev` → **Save** (pode deixar encoding, template e demais campos no padrão)
4. Ajuste a `DATABASE_URL` no `.env`:
   ```
   DATABASE_URL=postgresql://postgres:SUA_SENHA@localhost:5432/c4diagrams_dev
   ```

### Migrations

Schema versionado com [node-pg-migrate](https://github.com/salsita/node-pg-migrate).

```bash
npm run migrate:up                          # aplica todas as migrations pendentes
npm run migrate:down                         # desfaz a última migration
npm run migrate:create nome-da-migration     # cria uma nova migration
```

## Troubleshooting

**`ECONNREFUSED` ao rodar `migrate:up`**
O serviço do PostgreSQL não está rodando ou não reiniciou depois de alguma mudança de configuração. No Windows: `services.msc` → localizar o serviço `postgresql-x64-<versão>` → Iniciar/Reiniciar.

**Múltiplas versões do PostgreSQL instaladas ao mesmo tempo (ex: 17 e 18)**
Cada versão roda como um serviço/instalação separada. Se a porta padrão (5432) já estiver em uso pela versão antiga, a nova sobe numa porta alternativa (ex: 5433). Pra usar só uma versão: desinstale a antiga pelo Painel de Controle e, se necessário, ajuste a porta da que ficou em `postgresql.conf` (`C:\Program Files\PostgreSQL\<versão>\data\postgresql.conf`, linha `port = ...`), reiniciando o serviço depois.

**pgAdmin não conecta mas o banco está saudável**
Teste direto via `psql` antes de mexer no pgAdmin — isola se o problema é na configuração da conexão salva na ferramenta ou no PostgreSQL em si:
```bash
"C:\Program Files\PostgreSQL\<versão>\bin\psql.exe" -U postgres -h localhost -p 5432 -d c4diagrams_dev
```
Se conectar por aqui e listar as tabelas com `\dt`, o banco está ok — o problema é a **Port** salva nas Properties da conexão no pgAdmin (geralmente desatualizada depois de trocar de versão/porta do Postgres).
