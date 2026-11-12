# Medições dos Requisitos Não Funcionais

Resultados das medições dos RNFs do [RFC](../tree/main/RFC/capitulo-2/2.4-requisitos-nao-funcionais.md).

**Medido em 06/11/2026, na `main` (commit `b2df374`), em ambiente local:** navegador, backend e PostgreSQL na mesma máquina de desenvolvimento, com o frontend no servidor de desenvolvimento do Vite. Sem rede entre as partes, portanto os números **não representam a produção** (Azure App Service B1 e PostgreSQL B1ms). Funcionalidades ainda em revisão (#66, #67, #69 a #72) não estão incluídas.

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

**Resultado: pendente.** O RNF09 pede um valor definido por teste de carga, e ele precisa ser medido na produção. Estes números só mostram que a aplicação não falhou com 100 conexões numa máquina de desenvolvimento.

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

## Ainda sem medição

- **RNF03 (sugestões da IA):** depende dos créditos da Anthropic.
- **RNF07 (disponibilidade):** depende de o sistema ficar no ar durante o período medido.
- **RNF12 (usabilidade):** depende do teste com usuários.
