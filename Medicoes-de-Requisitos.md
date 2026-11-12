# Medições dos Requisitos Não Funcionais

Resultados das medições dos RNFs do [RFC](../tree/main/RFC/capitulo-2/2.4-requisitos-nao-funcionais.md).

**Medido em 06/11/2026, na `main` (commit `b2df374`), em ambiente local:** navegador, backend e PostgreSQL na mesma máquina de desenvolvimento, com o frontend no servidor de desenvolvimento do Vite. Sem rede entre as partes, portanto os números **não representam a produção** (Azure App Service B1 e PostgreSQL B1ms). Funcionalidades ainda em revisão (#66, #67, #69 a #72) não estão incluídas.

**Medido em produção em 12/11/2026:** o RNF09 (seção "Em produção") e o RNF03, em `https://c4diagrams.com.br`, e o RNF11 repetido na versão final.

## RNF01: operações de edição abaixo de 200 ms

Chrome sem interface (Playwright), janela de 1280×720, diagrama com 50 elementos e 49 relações.

| Operação | Amostras | Mediana | p95 | Pior | Como foi medido |
|---|---|---|---|---|---|
| Adicionar elemento | 10 | 38 ms | 117 ms | 117 ms | Do clique na paleta até o elemento estar na tela |
| Conectar elementos | 5 | 28 ms | 70 ms | 70 ms | De soltar o mouse até a relação estar na tela |
| Mover elemento | 372 quadros | 7 ms | 14 ms | 35 ms | Intervalo entre quadros durante o arraste |

**Resultado: atendido no ambiente local**, com folga. Salvar e validar não entram nessa conta: rodam depois da edição, sem bloqueá-la.

## RNF02: 50 elementos sem degradação perceptível

Mesmo diagrama: abriu em cerca de 340 ms, e o arraste rodou a cerca de 130 quadros por segundo, com o pior quadro em 35 ms.

**Resultado: atendido no ambiente local.** Sem interface, o navegador não limita os quadros à taxa do monitor, então o número vale como folga, e não como a taxa vista por um usuário.

## RNF09: usuários simultâneos

Teste de carga com `autocannon`, 10 s por cenário, contra o backend local. Diagrama de 50 elementos e 49 relações.

| Cenário | Conexões | Req/s | Mediana | p97,5 | p99 | Falhas |
|---|---|---|---|---|---|---|
| Listar projetos | 10 | 3.497 | 2 ms | 4 ms | 4 ms | 0 |
| Listar projetos | 50 | 3.292 | 15 ms | 18 ms | 19 ms | 0 |
| Listar projetos | 100 | 3.242 | 30 ms | 35 ms | 37 ms | 0 |
| Validar diagrama | 10 | 2.234 | 4 ms | 6 ms | 6 ms | 0 |
| Validar diagrama | 50 | 2.113 | 23 ms | 28 ms | 30 ms | 0 |
| Validar diagrama | 100 | 2.103 | 47 ms | 54 ms | 56 ms | 0 |
| Salvar diagrama | 10 | 1.619 | 5 ms | 8 ms | 10 ms | 0 |
| Salvar diagrama | 50 | 1.597 | 30 ms | 38 ms | 42 ms | 0 |
| Salvar diagrama | 100 | 1.540 | 63 ms | 78 ms | 84 ms | 0 |
| Login | 10 | 16 | 625 ms | 932 ms | — | 0 |

O login é o ponto mais lento, como esperado: o custo do bcrypt é intencional e protege as senhas.

Esses números só mostram que a aplicação não falhou com 100 conexões numa máquina de desenvolvimento. O valor do RNF09 vem do teste em produção, abaixo.

### Em produção (12/11/2026)

Contra `https://c4diagrams.com.br` (App Service B1, com 1 núcleo, e PostgreSQL B1ms, em Canada Central), a partir de uma máquina no Brasil, com uma conta de teste. Cada cenário rodou 20 s com 10, 25 e 50 conexões, com 5 s de pausa entre as rodadas. O roteiro parava a escada se mais de 1% das requisições falhasse ou se o p97,5 passasse de 3 s. O diagrama tinha 50 elementos e 49 relações, num projeto temporário apagado no fim.

| Cenário | Conexões | Req/s | Mediana | p97,5 | p99 | Falhas |
|---|---|---|---|---|---|---|
| Página inicial (arquivos estáticos) | 10 | 19 | 486 ms | 1.387 ms | 1.478 ms | 0 de 386 |
| Página inicial (arquivos estáticos) | 25 | 42 | 505 ms | 1.425 ms | 2.244 ms | 0 de 843 |
| Página inicial (arquivos estáticos) | 50 | 58 | 731 ms | 2.151 ms | 2.199 ms | 0 de 1.151 |
| Listar projetos | 10 | 33 | 253 ms | 661 ms | 1.192 ms | 0 de 657 |
| Listar projetos | 25 | 52 | 444 ms | 812 ms | 1.708 ms | 0 de 1.033 |
| Listar projetos | 50 | 39 | 1.121 ms | 2.240 ms | 4.781 ms | 0 de 772 |
| Abrir o projeto (diagramas) | 10 | 36 | 262 ms | 576 ms | 688 ms | 0 de 724 |
| Abrir o projeto (diagramas) | 25 | 36 | 545 ms | 1.680 ms | 2.676 ms | 0 de 722 |
| Abrir o projeto (diagramas) | 50 | 41 | 993 ms | 3.920 ms | 5.666 ms | 0 de 816 |
| Validar 50 elementos | 10 | 34 | 278 ms | 689 ms | 728 ms | 0 de 681 |
| Validar 50 elementos | 25 | 38 | 606 ms | 1.360 ms | 1.439 ms | 0 de 769 |
| Validar 50 elementos | 50 | 44 | 989 ms | 2.784 ms | 4.855 ms | 0 de 882 |

**Leitura:**
- **Nenhuma falha** em 9.384 requisições, nem com 50 conexões.
- A vazão para em **35 a 55 requisições por segundo**. Acima disso, mais conexões só aumentam a fila: com 50, a mediana passa de 1 s e o p97,5 vai a 2–4 s. O gargalo é o plano B1, com um núcleo.
- Com 10 conexões, a mediana de ~250 ms é quase toda distância: o servidor fica no Canadá e o teste partiu do Brasil. No ambiente local, as mesmas rotas respondem em menos de 10 ms.
- Cada conexão do teste pede sem parar. Uma pessoa editando gera bem menos: a validação e o salvamento automático rodam depois de uma pausa na edição (2 s no salvamento), e listar ou abrir projetos acontece uma vez por visita. Contando uma requisição a cada 5 s por pessoa, que é uma estimativa folgada, as ~36 req/s com 25 conexões equivalem a mais de 150 pessoas editando ao mesmo tempo.

**Resultado: valor definido e atendido.** O RNF09 fica em **25 conexões simultâneas contínuas sem falhas, com mediana abaixo de 1 s e p97,5 abaixo de 2 s** no plano B1. Isso equivale, de forma conservadora, a **100 usuários editando ao mesmo tempo**. Com 50 conexões, a aplicação continua sem falhas, mas a espera passa do limite. O caminho para crescer é subir o plano ou o número de instâncias, sem mudar o código.

## RNF11: 1280×720 em Chrome, Edge e Firefox

**Repetido em 12/11/2026, na `main` (commit `858c7b4`, depois da #80)**, com todas as telas do MVP, incluindo a visualização compartilhada. Sem interface (Playwright): Chrome 157, Edge 157 e Firefox 131. O Firefox é a versão empacotada pelo Playwright, e não a estável mais recente, que o RNF pede.

| Verificação | Chrome | Edge | Firefox |
|---|---|---|---|
| Rolagem lateral (home, login, cadastro, recuperar senha, projetos, editor e visualização compartilhada) | Nenhuma | Nenhuma | Nenhuma |
| Painéis do editor sobrepostos ou fora da tela | Nenhum | Nenhum | Nenhum |
| Visualização compartilhada: painel de detalhes, legenda, abas e zoom sobrepostos ou fora da tela | Nenhum | Nenhum | Nenhum |
| Modal do elemento cabe na tela | Sim | Sim | Sim |
| Erros no console | Nenhum | Nenhum | Nenhum |

**Resultado: atendido.** Ressalvas:
- o Firefox medido é o do Playwright, porque o Playwright não controla o Firefox estável;
- em 1280×720, o painel de detalhes da visualização pode cobrir parte de um elemento perto da borda esquerda; arrastar a visão ou fechar o painel resolve.

## RNF03: tempo da validação e das sugestões da IA

**Validação (até 1 s):** a rota de validação de um diagrama de 50 elementos respondeu em produção com mediana de 278 ms e p97,5 de 689 ms, sob 10 conexões simultâneas (tabela do RNF09). Esse número já inclui a distância até o Canadá. Sem carga, fica bem abaixo disso. **Atendido.**

**Sugestões da IA (até 30 s, alvo de ~10 s; até 90 s na análise aprofundada):** medidas em 12/11/2026 em `https://c4diagrams.com.br`, com o projeto de exemplo, num projeto temporário apagado no fim. O tempo vai do envio do pedido até a resposta completa.

| Nível | Pedido | Tempo | Sugestões válidas | Modelo |
|---|---|---|---|---|
| Contexto | Sugestões | 8,1 s | 4 | Claude Haiku |
| Container | Sugestões | 6,5 s | 6 | Claude Haiku |
| Componente | Sugestões | 15,0 s | 6 | Claude Haiku |
| Contexto | Sugestões | 5,9 s | 6 | Claude Haiku |
| Container | Sugestões | 10,8 s | 6 | Claude Haiku |
| Container | Análise aprofundada | 27,1 s | 8 | Claude Opus |

**Resultado: atendido.**
- As sugestões levaram de 5,9 s a 15,0 s, com mediana de 8,1 s: todas abaixo dos 30 s, e 3 de 5 dentro do alvo de ~10 s.
- O nível de Componente foi o mais lento, porque leva junto o contexto dos outros dois níveis.
- A análise aprofundada levou 27,1 s, bem abaixo dos 90 s.
- Nenhum pedido precisou escalar para o Opus: o motor do RF17 aceitou as respostas do Haiku.
- Todas as sugestões devolvidas passaram pela conferência do motor. As descartadas não aparecem na tabela.

## Ainda sem medição

- **RNF07 (disponibilidade):** depende de o sistema ficar no ar durante o período medido.
- **RNF12 (usabilidade):** depende do teste com usuários.
