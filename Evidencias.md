# Evidências: testes, CI/CD e monitoramento

Prints e links que mostram a cobertura de testes, o pipeline de CI/CD e o monitoramento do C4Diagrams. A explicação de cada estratégia está em [Testes e Qualidade](Guia-Testes-e-Qualidade) e no [Guia de Deploy](Guia-de-Deploy).

- [Cobertura de testes](#cobertura-de-testes)
- [CI/CD](#cicd)
- [Monitoramento](#monitoramento)

## Cobertura de testes

| | Backend | Frontend | Meta da disciplina |
|---|---|---|---|
| Testes | 499 (34 arquivos, Jest) | 722 (61 arquivos, Vitest) | — |
| Cobertura de instruções (relatório local) | 99,4% | 97,9% | 75% / 25% |
| Cobertura no SonarCloud | 98,2% | 97,2% | — |

Os testes foram escritos com TDD: cada mudança começou por um teste que falhava. O backend testa os repositories contra um PostgreSQL real, os services com mocks e as rotas de ponta a ponta ([estratégia completa](Guia-Testes-e-Qualidade)).

### Relatório de cobertura do backend (`npm run test:coverage`)

![Relatório de cobertura do backend](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/cobertura-backend.png)

### Relatório de cobertura do frontend (`npm run test:coverage`)

![Relatório de cobertura do frontend](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/cobertura-frontend.png)

### SonarCloud

Cada PR é analisado. Os dois projetos estão com o *quality gate* aprovado e nota A em segurança, confiabilidade e manutenção.

- Painel ao vivo: [backend](https://sonarcloud.io/summary/overall?id=jgtamanini_C4Diagrams_backend&branch=main) · [frontend](https://sonarcloud.io/summary/overall?id=jgtamanini_C4Diagrams_frontend&branch=main)

![SonarCloud do backend](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/sonar-backend.png)

![SonarCloud do frontend](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/sonar-frontend.png)

## CI/CD

Quatro workflows no GitHub Actions ([detalhes](Guia-Testes-e-Qualidade#o-que-uma-pr-precisa-passar)):

| Workflow | Quando | O que faz |
|---|---|---|
| Backend CI | PR e push na `main` | Migrações num PostgreSQL de serviço, testes com cobertura, health check e SonarCloud |
| Frontend CI | PR e push na `main` | Lint, testes com cobertura, build e SonarCloud |
| Docker Image | PR | Monta a imagem de produção, teste de fumaça e teste de regressão |
| Deploy | Push na `main` (ou manual) | Imagem no GHCR → login na Azure por OIDC → troca de imagem → espera o `/api/health` responder com o commit novo → rollback automático se falhar |

- Execuções ao vivo: [GitHub Actions](https://github.com/JGTamanini/C4Diagrams/actions)

### Histórico de execuções

![Execuções do GitHub Actions](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/actions-execucoes.png)

### Um deploy completo

Os dois jobs do `deploy.yml`: montar, testar e publicar a imagem; depois publicar no Azure App Service, com o endereço de produção no resultado.

![Execução do deploy](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/actions-deploy.png)

## Monitoramento

| Camada | Ferramenta | O que mostra |
|---|---|---|
| Aplicação (APM) | **New Relic** (agente Node.js, ligado pela variável `NEW_RELIC_LICENSE_KEY`) | Requisições por minuto, tempo de resposta por rota, taxa de erros, rastreio de transações e consultas ao banco |
| Saúde | Rota `GET /api/health` | Versão em produção (commit) e conexão com o banco. O deploy só termina quando ela responde com o commit novo |
| Logs | Azure App Service → **Log stream** | Saída do container: erros não tratados (`console.error`), acessos negados (sem revelar o motivo) e falhas de e-mail e de IA |
| Qualidade em produção | Medições dos RNFs | Carga, tempo de resposta e tempo da IA medidos em produção ([Medições](Medicoes-de-Requisitos)) |

Erros conhecidos viram respostas HTTP com mensagem para o usuário ([errorHandler](../blob/main/backend/src/middlewares/errorHandler.js)); erros inesperados são registrados no log e respondem 500 sem detalhes internos.

### New Relic: visão geral da aplicação

Tempo das transações web separado entre Node.js e PostgreSQL, Apdex (satisfação com o tempo de resposta), vazão em requisições por minuto e taxa de erros, em uma janela de 30 minutos de uso em produção. A taxa de erros ficou em 0%; o pico isolado de tempo coincide com o pico de vazão.

![New Relic: tempo de resposta, Apdex, vazão e erros](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/newrelic-resumo.png)

### New Relic: transações

As rotas que mais consomem tempo, com o tempo médio de resposta, a taxa de erros e a vazão de cada uma. O `GET /api/health` aparece no topo porque recebe chamadas automáticas em intervalos regulares (é também a rota que o deploy usa para confirmar a versão no ar), enquanto as demais rotas dependem do uso.

![New Relic: transações mais demoradas](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/newrelic-transacoes.png)

### New Relic: detalhe de uma transação

A página do app (`GET /`): tempo médio de 22,6 ms, mediana de 17,9 ms e p95 de 108 ms, com a divisão do tempo por etapa (cada middleware do Express, como `helmet`, `cors` e o parser de JSON) e Apdex de 0,97.

![New Relic: detalhe da transação GET /](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/newrelic-transacao-detalhe.png)

### Health check em produção

[c4diagrams.com.br/api/health](https://c4diagrams.com.br/api/health):

![Resposta do health check em produção](https://raw.githubusercontent.com/wiki/JGTamanini/C4Diagrams/imagens/evidencias/producao-health.png)
