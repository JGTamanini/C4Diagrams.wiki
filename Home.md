# C4Diagrams

Aplicação web para criação de diagramas de arquitetura de software usando o modelo C4, com assistência inteligente de IA. Desenvolvido como Trabalho de Conclusão de Curso (TCC) em Engenharia de Software.

Esta Wiki reúne documentação operacional e técnica complementar ao **RFC** (documento principal do projeto, com ~50 páginas, cobrindo visão de produto, requisitos, arquitetura, segurança e planejamento). Aqui ficam guias de setup, decisões de arquitetura registradas ao longo da implementação, e o fluxo de contribuição.

## Onde encontrar o quê

| Preciso de... | Onde está |
|---|---|
| Visão de produto, requisitos funcionais/não funcionais, modelo de dados completo | [RFC](../tree/main/RFC) (pasta `RFC/` no repositório) |
| Rodar o projeto localmente | [Guia de Setup](Guia-de-Setup) |
| Publicar em produção, reproduzir o ambiente | [Guia de Deploy](Guia-de-Deploy) |
| Resultados de desempenho, carga e navegadores | [Medições dos Requisitos](Medicoes-de-Requisitos) |
| Entender por que uma decisão técnica foi tomada | [Decisões de Arquitetura](Decisoes-de-Arquitetura) |
| Abrir uma issue, criar um PR, revisar código | [Guia de Contribuição](Guia-de-Contribuicao) |
| Acompanhar o progresso do projeto | [Board do projeto](../projects) — organizado por Status (Backlog/Todo/In Progress/Done) e Milestone (M1 a M6, conforme o cronograma do RFC) |

## Estrutura da aplicação

```
frontend/    # React + React Flow (@xyflow/react)
backend/     # Node.js + Express + PostgreSQL
infra/       # Configuração do ambiente na Azure
Dockerfile   # Imagem única: a API serve também o frontend compilado
```

## Stack

- **Frontend**: React + React Flow
- **Backend**: Node.js + Express (Controllers/Services/Repositories) + PostgreSQL
- **IA**: Anthropic Claude API
- **CI/CD**: GitHub Actions + SonarCloud
- **Hospedagem**: Azure App Service + Azure Database for PostgreSQL
- **Monitoramento**: New Relic
- **Repositório**: [github.com/JGTamanini/C4Diagrams](https://github.com/JGTamanini/C4Diagrams)
