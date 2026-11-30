# Guia: Assistência por IA

Como funcionam as sugestões do assistente (RF16), quanto custam, o que acontece quando a IA falha e como rodar sem chave da API.

## O fluxo de um pedido

```
Usuário pede sugestões
   │
   ▼
1. Limites ── estourou? ──► 429 "volte amanhã"
   │ (reserva o pedido antes de chamar a IA)
   ▼
2. Claude Haiku gera as sugestões (resposta em JSON, formato fechado)
   │
   ▼
3. Motor de validação C4 confere cada sugestão ── inválida? ──► descartada, com o motivo
   │
   ▼
4. Resposta fraca? (nada útil, ou mais da metade descartada)
   │ sim ──► uma escalada para o Claude Opus, com a lista do que foi descartado
   ▼
5. Até 8 sugestões voltam ao usuário
```

- **Código:** [`ai.service.js`](../blob/main/backend/src/services/ai.service.js) (`suggest`) orquestra; [`ai.provider.js`](../blob/main/backend/src/services/ai.provider.js) chama a API da Anthropic; [`ai.suggestionCheck.js`](../blob/main/backend/src/services/ai.suggestionCheck.js) confere as sugestões; [`ai.prompt.js`](../blob/main/backend/src/services/ai.prompt.js) monta o pedido.
- **Parâmetros:** modelos, tempos máximos, limites e preços ficam num lugar só, [`config/ai.js`](../blob/main/backend/src/config/ai.js).
- **Análise aprofundada:** vai direto ao Claude Opus, com um raciocínio maior.

### Por que conferir com o motor

A IA às vezes sugere um elemento fora do nível, uma relação repetida ou um elemento que já existe. O motor de validação ([Validação C4](Guia-Validacao-C4)) aplica cada sugestão "de mentira" numa cópia do diagrama e descarta o que quebraria as regras. Assim, o usuário só vê sugestões que cabem no diagrama dele.

### O que a IA pode e não pode fazer (RN12)

As sugestões só orientam. A IA nunca altera o diagrama: cada sugestão é um item de checklist que a pessoa aplica no canvas, e o item é marcado como feito quando a mudança aparece. O texto do diagrama é enviado à Anthropic só quando a pessoa pede, e a tela avisa disso.

## Limites e custo

| Limite | Valor |
|---|---|
| Pedidos de sugestões por pessoa por dia | 20 |
| Análises aprofundadas por pessoa por dia | 3 |
| Escaladas para o Opus por pessoa por dia | 5 |
| Teto de gasto do sistema inteiro por dia | US$ 1 |

- O "dia" é o de Brasília.
- **Reserva antes da chamada:** a contagem e a gravação acontecem numa mesma transação, com uma trava no banco (`pg_advisory_xact_lock`), em [`aiUsage.repository.js`](../blob/main/backend/src/repositories/aiUsage.repository.js). Sem isso, 30 pedidos simultâneos passariam todos pela conferência antes de algum ser gravado e furariam o limite. Esse problema apareceu no code review da PR #66.
- A reserva entra com o custo máximo estimado; quando a API responde, ele é trocado pelo custo real informado por ela.

## Quando a IA falha

| Falha | Exemplos | O que acontece |
|---|---|---|
| Permanente | Chave inválida, sem créditos, sem permissão (401, 402, 403, 404) | Resposta **503** e a aba avisa que está indisponível. A reserva é desfeita. O resto do editor continua funcionando |
| Passageira | Tempo esgotado (30 s no Haiku, 90 s no Opus), erro 5xx, rede | Já houve uma nova tentativa automática. Se nada útil sobrar, resposta **502** "tente de novo em instantes". O pedido conta no limite, com custo zero |
| Resposta ruim | Recusa, resposta cortada, JSON fora do formato | Igual à passageira; pode escalar para o Opus |

## Modos de funcionamento

Definidos em `resolveAiMode` ([`config/ai.js`](../blob/main/backend/src/config/ai.js)):

| Modo | Quando | Comportamento |
|---|---|---|
| `anthropic` | `ANTHROPIC_API_KEY` definida | Sugestões reais |
| `demo` | `AI_DEMO=true` e **fora** de produção | Sugestões de exemplo montadas a partir do próprio diagrama, sem chamar a IA e sem custo. A tela mostra uma faixa avisando |
| `disabled` | Nenhum dos dois | A aba Sugestões avisa que está indisponível |

Para desenvolver sem chave, use o modo demonstração ([Guia de Setup](Guia-de-Setup)).

## Desempenho medido

Em produção, as sugestões levaram de 5,9 s a 15 s (mediana de 8,1 s), abaixo do limite de 30 s; a análise aprofundada, 27,1 s, abaixo de 90 s. Detalhes em [Medições](Medicoes-de-Requisitos#rnf03-tempo-da-validação-e-das-sugestões-da-ia).
