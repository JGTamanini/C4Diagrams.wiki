# C4Diagrams

Aplicação web para criar diagramas de arquitetura no **modelo C4**, com validação estrutural em tempo real e assistência por IA. Trabalho de Conclusão de Curso em Engenharia de Software (Católica SC).

- **Em produção:** [c4diagrams.com.br](https://c4diagrams.com.br)
- **Repositório:** [github.com/JGTamanini/C4Diagrams](https://github.com/JGTamanini/C4Diagrams)
- **Documento principal:** o [RFC](../tree/main/RFC), com visão de produto, requisitos, arquitetura, segurança e planejamento

Esta Wiki é o guia prático do projeto: como ele funciona, como rodar, como publicar e como contribuir.

## Por onde começar

| Quero… | Leia |
|---|---|
| Avaliar o sistema em produção | [Roteiro do Avaliador](Roteiro-do-Avaliador) e [Evidências de testes, CI/CD e monitoramento](Evidencias) |
| Entender o que o sistema faz | [Requisitos e Funcionalidades](Requisitos-e-Funcionalidades) e [Casos de Uso](Casos-de-Uso) |
| Entender como ele é construído | [Arquitetura](Arquitetura) |
| Rodar na minha máquina | [Guia de Setup](Guia-de-Setup) |
| Contribuir com código | [Guia de Contribuição](Guia-de-Contribuicao) e [Testes e Qualidade](Guia-Testes-e-Qualidade) |
| Publicar ou operar a produção | [Guia de Deploy](Guia-de-Deploy) |
| Saber por que algo foi feito de certo jeito | [Decisões de Arquitetura](Decisoes-de-Arquitetura) |
| Ver os resultados de desempenho | [Medições dos Requisitos](Medicoes-de-Requisitos) |

## Guias por assunto

- [Validação C4](Guia-Validacao-C4): as regras do motor de validação e como mudar uma regra ou acrescentar um tipo de elemento.
- [Assistência por IA](Guia-Assistencia-IA): o fluxo Haiku → motor de validação → Opus, os limites diários, o custo e o que acontece quando a IA falha.
- [Segurança](Guia-Seguranca): autenticação, isolamento entre usuários, proteção contra injeção e XSS, e o que fica no navegador.
- [Testes e Qualidade](Guia-Testes-e-Qualidade): a estratégia por camada, como rodar e ler a cobertura, e os checks de cada PR.

## Em resumo

| | |
|---|---|
| Frontend | React, Vite e React Flow (`@xyflow/react`) |
| Backend | Node.js e Express, em camadas (routes → controllers → services → repositories) |
| Banco | PostgreSQL; cada nível do diagrama é um documento `jsonb` |
| IA | Anthropic: Claude Haiku nas sugestões, Claude Opus na análise aprofundada |
| Hospedagem | Azure App Service (container) e Azure Database for PostgreSQL, em domínio próprio |
| CI/CD | GitHub Actions, com deploy por OIDC, verificação de saúde e rollback automático |
| Qualidade | TDD, 1.221 testes, SonarCloud |
| Monitoramento | New Relic |
| Acompanhamento | [Board do projeto](../projects), por Status e Milestone (M1 a M6, conforme o cronograma do RFC) |

## Estrutura do repositório

```
frontend/    # React + React Flow
backend/     # Node.js + Express + PostgreSQL (migrações em backend/migrations)
infra/       # Configuração do ambiente na Azure
RFC/         # Documento principal do projeto
Dockerfile   # Imagem única: a API serve também o frontend compilado
```
