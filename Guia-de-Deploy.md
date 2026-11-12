# Guia de Deploy

Como o C4Diagrams é publicado em produção e como reproduzir o ambiente do zero. O deploy é sempre feito pelo GitHub Actions: não há publicação manual, SSH nem FTP (o acesso por FTP e por credenciais básicas fica desligado no Web App).

**Produção:** https://c4diagrams.com.br (o endereço `c4diagrams-aubseke6gwheaqa5.canadacentral-01.azurewebsites.net` continua respondendo)

## Visão geral

```
push na main ──▶ GitHub Actions ──▶ imagem Docker ──▶ GitHub Container Registry
                                                            │
                     login por OIDC (sem senha guardada)    ▼
                 Azure App Service (container) ──▶ Azure Database for PostgreSQL
                                │
                                └──▶ New Relic (monitoramento)
```

| Peça | Recurso | Observação |
|---|---|---|
| Aplicação | Azure App Service `c4diagrams` (plano B1, Linux, container) | Uma imagem só: a API Express serve também o frontend compilado, no mesmo endereço |
| Banco | Azure Database for PostgreSQL Flexible Server `c4diagrams-database` (B1ms, PostgreSQL 18) | TLS obrigatório; firewall liberado só para os IPs de saída do Web App |
| Imagem | `ghcr.io/jgtamanini/c4diagrams` | Publicada com a tag do commit e `latest` |
| Monitoramento | New Relic (plano gratuito) | Requisições, tempo de resposta por rota, erros e consultas ao banco |
| Domínio | `c4diagrams.com.br` (Registro.br) | Certificado TLS gerenciado pelo App Service, gratuito e renovado sozinho |
| E-mail | Resend, subdomínio `mail.c4diagrams.com.br` | Verificação de e-mail e recuperação de senha; DKIM, SPF e DMARC no DNS |
| IA | Anthropic Claude API | Opcional: sem a chave, as sugestões ficam indisponíveis e o resto funciona (RF16, PR #66) |

Tudo fica no grupo de recursos `c4diagrams` (Canada Central).

## Como uma publicação acontece

O workflow [`deploy.yml`](../blob/main/.github/workflows/deploy.yml) roda a cada push na `main` que altere `Dockerfile`, `.dockerignore`, `backend/`, `frontend/` ou o próprio workflow. Também pode ser disparado à mão em **Actions → Deploy → Run workflow**. Um deploy por vez: um novo push espera o anterior terminar.

**Job 1: montar, testar e publicar a imagem**
1. Monta a imagem de produção com o commit embutido (`APP_VERSION`).
2. Teste de fumaça: sobe a imagem com um PostgreSQL de serviço e confere se `/api/health` responde com a versão certa e se a raiz serve o frontend.
3. Teste de regressão do agente do New Relic com uma requisição HTTP de saída.
4. Publica a imagem no GitHub Container Registry.

**Job 2: publicar no App Service** (ambiente `production`)
1. Login na Azure por OIDC.
2. Guarda a imagem atual, para poder reverter.
3. Aplica as variáveis da aplicação (tabela abaixo).
4. Aponta o Web App para a nova imagem.
5. Consulta `/api/health` por até 8 minutos, até a **versão nova** responder com `"database":"connected"`.
6. Se algo falhar, **reverte sozinho** para a imagem anterior.

Ao iniciar, o container roda as migrações pendentes (`npm run start:prod`) e só então sobe o servidor.

## Configurar do zero

### 1. Recursos na Azure

Crie uma vez no portal: o grupo de recursos, o plano B1 Linux, o Web App (container) e o PostgreSQL Flexible Server. Os nomes usados estão no início de [`infra/azure/configurar.sh`](../blob/main/infra/azure/configurar.sh).

### 2. Script de configuração

Com a [CLI da Azure](https://learn.microsoft.com/cli/azure/) instalada:

```bash
az login
bash infra/azure/configurar.sh
```

O script pode ser executado de novo, porque cada passo confere o estado antes de alterar, e não cria recurso pago. Ele:
- cria o banco da aplicação e libera a extensão `pgcrypto`, usada pelas migrações;
- deixa no firewall do banco só os IPs de saída do Web App e remove regras amplas;
- desliga FTP e credenciais básicas, liga o Always On e define o health check em `/api/health`;
- cria a identidade do GitHub Actions (OIDC), restrita ao ambiente `production` e a este Web App, com o papel **Website Contributor**.

No fim, ele mostra os valores das variáveis do passo seguinte.

### 3. Configuração no GitHub

Crie o ambiente **`production`** em **Settings → Environments**, restrito à branch `main`.

**Variáveis do ambiente**, com os valores mostrados pelo script:

| Variável | O que é |
|---|---|
| `AZURE_CLIENT_ID` | Identidade do GitHub Actions |
| `AZURE_TENANT_ID` | Diretório da Azure |
| `AZURE_SUBSCRIPTION_ID` | Assinatura da Azure |

**Segredos** (**Settings → Secrets and variables → Actions**):

| Segredo | Obrigatório | O que é |
|---|---|---|
| `DATABASE_URL` | Sim | Conexão com o banco de produção |
| `JWT_SECRET` | Sim | Assinatura das sessões; no mínimo 32 caracteres |
| `RESEND_API_KEY` | Sim | Envio de e-mail |
| `NEW_RELIC_LICENSE_KEY` | Não | Sem ela, a telemetria fica desligada |
| `ANTHROPIC_API_KEY` | Não | Sem ela, as sugestões da IA ficam indisponíveis (PR #66) |

Em produção, o servidor **não sobe** se faltar uma variável obrigatória, e a mensagem de erro lista quais.

**Variáveis do repositório** (**Settings → Secrets and variables → Actions → Variables**). Não são segredos, e cada uma tem um padrão no `deploy.yml`:

| Variável | Valor em produção | Padrão | Quando ligar |
|---|---|---|---|
| `APP_URL` | `https://c4diagrams.com.br` | o endereço `azurewebsites.net` | Quando o domínio estiver "Seguro" no Azure. É a base dos links dos e-mails |
| `EMAIL_FROM` | `C4Diagrams <nao-responda@mail.c4diagrams.com.br>` | `onboarding@resend.dev` | Quando o Resend mostrar o domínio como verificado. O endereço precisa ser do domínio verificado |
| `REQUIRE_EMAIL_VERIFICATION` | `true` | `false` | Só depois de um e-mail de cadastro chegar a outra pessoa. Antes disso, ninguém conseguiria entrar |

As variáveis entram em produção no próximo deploy.

### 4. Primeira publicação

Dispare **Actions → Deploy → Run workflow**. O pacote da imagem é criado no primeiro push ao GitHub Container Registry.

### 5. Domínio próprio e e-mail

**Domínio no App Service.** No Registro.br (modo avançado da zona DNS):

| Tipo | Nome | Dados |
|---|---|---|
| A | (o próprio domínio) | o IP mostrado pelo Azure em **Domínios personalizados** |
| TXT | `asuid` | o ID de verificação mostrado pelo Azure |

No portal, em **Web App → Domínios personalizados**, adicione o domínio e valide. Depois, em **Adicionar associação**, escolha **Certificado Gerenciado do Serviço de Aplicativo** com **SNI SSL**. O status passa a "Seguro" em alguns minutos. Confira **Somente HTTPS** em **Configuração**.

**Remetente no Resend.** Adicione o subdomínio `mail.c4diagrams.com.br` no Resend e copie os registros que ele mostrar para o Registro.br: um TXT de DKIM (`resend._domainkey.mail`) e os registros de envio (`send.mail` e, se pedido, `rsend.mail`). Acrescente o DMARC: TXT `_dmarc.mail` com `v=DMARC1; p=none;`.

Por fim, cadastre as variáveis do passo 3 nessa ordem: `APP_URL`, `EMAIL_FROM` e, depois de testar o e-mail, `REQUIRE_EMAIL_VERIFICATION`.

## Operação

**Conferir a versão no ar**

```bash
curl https://c4diagrams.com.br/api/health
```

O campo `version` traz o commit, e `database` deve ser `connected`.

**Ligar e desligar os recursos**

Ao ligar pelo portal, **ligue o banco primeiro** e espere ele ficar disponível antes do Web App. Na ordem contrária, o container sobe sem banco, as migrações falham e o portal mostra erros de integridade até o próximo reinício.

**Publicar de novo a mesma versão**

Em **Actions**, abra a última execução do Deploy e use **Re-run all jobs**.

**Voltar para uma versão anterior**

Reverta o commit na `main`: o deploy roda normalmente. A reversão automática só cobre falha durante a publicação.

**Ligar a IA**

Coloque créditos no Console da Anthropic, cadastre o segredo `ANTHROPIC_API_KEY` e rode um deploy. Sem créditos, a aba Sugestões avisa que está indisponível, e o motivo vai para o log.

**Logs e métricas**

- Logs da aplicação: portal da Azure → Web App → **Log stream**.
- Métricas, erros e tempo de resposta: painel do New Relic, aplicação `C4Diagrams`.

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Deploy falha em "Verificar a publicação" | Web App ou banco desligados | Ligue o banco, depois o Web App, e rode de novo |
| Erros de integridade logo depois de ligar | O Web App subiu antes do banco | Reinicie o Web App com o banco já disponível |
| Migração falha com erro de extensão | `pgcrypto` não liberada no servidor | Rode `infra/azure/configurar.sh` |
| Banco recusa a conexão depois de mudar o plano do Web App | Os IPs de saída mudaram | Rode `infra/azure/configurar.sh`, que atualiza o firewall |
| Servidor não sobe e lista variáveis ausentes | Falta um segredo no GitHub | Cadastre o segredo e rode o deploy de novo |
| Azure não valida o domínio, mesmo com o DNS propagado | O TXT foi criado no domínio raiz, e não em `asuid` | Corrija o nome para `asuid`; espere uns 15 min (o Azure guarda a resposta negativa) e valide de novo |
| Domínio aparece com "Nenhuma associação" | O domínio foi validado, mas ainda não tem certificado | Adicione a associação com o certificado gerenciado (passo 5) |
| E-mails só chegam para o dono da conta do Resend | `EMAIL_FROM` fora do domínio verificado | Use um endereço `@mail.c4diagrams.com.br` e rode o deploy |
| Ninguém consegue entrar depois de ligar a verificação | Os e-mails de confirmação não estão chegando | Desligue `REQUIRE_EMAIL_VERIFICATION` (valor `false`), rode o deploy e confira o Resend |
| Variável mudou, mas a produção não | As variáveis só valem no próximo deploy | **Actions → Deploy → Run workflow** |
