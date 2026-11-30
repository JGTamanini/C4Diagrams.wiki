# Guia: Validação C4

Como o C4Diagrams confere a estrutura dos diagramas (RF17), quais são as regras e onde mudar uma regra ou acrescentar um tipo de elemento.

## Como funciona

O motor de validação é uma função pura no backend: recebe o diagrama de um nível (e os outros níveis do projeto, para as regras entre níveis) e devolve uma lista de problemas, cada um com gravidade, código e mensagem.

- **Arquivo:** [`backend/src/services/c4.validation.js`](../blob/main/backend/src/services/c4.validation.js), função `validateDiagram`.
- **Vocabulário do C4:** [`backend/src/domain/c4.js`](../blob/main/backend/src/domain/c4.js), com os níveis, os tipos de elemento e `LEVEL_ELEMENTS` (quais tipos cabem em cada nível).

Ele roda em dois momentos:

| Quando | Quem chama | O que acontece |
|---|---|---|
| Enquanto a pessoa edita | [`useDiagramValidation`](../blob/main/frontend/src/hooks/useDiagramValidation.js) chama `POST /api/projects/:id/diagrams/:level/validate` 400 ms depois da última mudança | O painel **Assistente → Validação** mostra a lista. Mover elementos não dispara validação, porque a posição não entra em nenhuma regra |
| Ao salvar | [`diagram.service.js`](../blob/main/backend/src/services/diagram.service.js), em `saveDiagram` | Só os **erros** são conferidos. Um erro **novo** impede o salvamento; um erro que já estava salvo não trava o salvamento automático |

O mesmo motor também confere cada sugestão da IA antes de ela aparecer ([Assistência por IA](Guia-Assistencia-IA)).

## Gravidades

| Gravidade | Efeito | Por quê |
|---|---|---|
| **Erro** | Impede o salvamento | Viola uma regra de negócio (RN08) ou deixa o diagrama ambíguo |
| **Aviso** | Só orienta | Inconsistência de boa prática; não pode travar quem ainda está construindo (RN11) |
| **Informação** | Só orienta | Detalhe que a notação C4 recomenda, como descrição e tecnologia |

## As regras

| Código | Gravidade | Quando aparece |
|---|---|---|
| `ELEMENT_NOT_ALLOWED_IN_LEVEL` | Erro | Elemento que não pertence ao nível (por exemplo, um Componente no Contexto) |
| `DUPLICATE_RELATIONSHIP` | Erro | Duas relações entre o mesmo par de elementos, em qualquer sentido |
| `CONTEXT_WITHOUT_SYSTEM` | Aviso | Contexto sem um Sistema de Software, que é o foco do diagrama |
| `CONTEXT_WITHOUT_PERSON` | Aviso | Contexto sem nenhuma Pessoa |
| `CONTAINER_LEVEL_WITHOUT_CONTAINER` | Aviso | Nível de Containers sem nenhum container ou banco de dados |
| `COMPONENT_LEVEL_WITHOUT_COMPONENT` | Aviso | Nível de Componentes sem nenhum componente |
| `PARENT_LEVEL_EMPTY` / `PARENT_LEVEL_WITHOUT_FOCUS` | Aviso | O nível acima está vazio ou não tem o elemento que este nível detalha |
| `LEVEL_SCOPE_NOT_CHOSEN` / `LEVEL_SCOPE_NOT_FOUND` | Aviso | Não foi escolhido qual elemento este nível detalha, ou ele não existe mais |
| `MISSING_IN_PARENT_LEVEL` | Aviso | Pessoa, sistema externo ou container que não aparece no nível acima |
| `ISOLATED_ELEMENT` | Aviso | Elemento sem nenhuma relação |
| `MISSING_TECHNOLOGY` | Informação | Container ou componente sem tecnologia |
| `MISSING_DESCRIPTION` | Informação | Elemento sem descrição |
| `RELATIONSHIP_WITHOUT_TECHNOLOGY` | Informação | Relação sem tecnologia ou protocolo, nos níveis de Containers e Componentes |

### Elementos permitidos por nível (RN08)

| Nível | Elementos |
|---|---|
| Contexto | Pessoa, Sistema de Software, Sistema Externo |
| Containers | Pessoa, Sistema Externo, Container, Banco de Dados |
| Componentes | Pessoa, Sistema Externo, Container, Banco de Dados, Componente |

Pessoas e sistemas externos continuam aparecendo nos níveis de detalhe como contexto. No nível de Componentes, os containers vizinhos também.

## Como mudar

### Acrescentar um tipo de elemento ou mudar o que cabe num nível (RNF10)
1. Backend: o tipo em `NODE_TYPES` e o nível em `LEVEL_ELEMENTS`, em [`domain/c4.js`](../blob/main/backend/src/domain/c4.js).
2. Frontend: a mesma tabela em [`constants/c4Notation.js`](../blob/main/frontend/src/constants/c4Notation.js), além da forma e da cor do elemento.
3. Rode os testes: [`tests/services/c4.validation.test.js`](../blob/main/backend/tests/services/c4.validation.test.js) aponta o que mudou.

Por exemplo, acrescentar `'c4-component'` ao `context` faz o teste da RN08 falhar, porque o Componente passa a ser aceito no Contexto.

### Acrescentar uma regra
1. Escreva primeiro o teste em `c4.validation.test.js`, com o diagrama que deve gerar o problema (TDD).
2. Crie a regra na função do grupo certo: `findViolations` (erros), `levelWarnings`, `nodeWarnings` ou `edgeWarnings`, com `issue(gravidade, 'CODIGO', mensagem, { nodeId })`.
3. A mensagem é para o usuário: diga o que está errado e como resolver (RNF13).

**Cuidado com erros novos:** uma regra de erro passa a bloquear o salvamento de diagramas que já existem quando forem editados. Prefira aviso, a menos que o diagrama fique realmente inválido.
