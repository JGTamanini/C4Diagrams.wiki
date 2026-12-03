# Roteiro do Avaliador

Um caminho de cerca de 20 minutos pelas funcionalidades do C4Diagrams em produção, cobrindo os três fluxos de negócio ([Requisitos e Funcionalidades](Requisitos-e-Funcionalidades)).

- **Endereço:** [c4diagrams.com.br](https://c4diagrams.com.br)
- **Contas de demonstração:** as credenciais estão no formulário de entrega. Cada conta já tem o projeto **C4Diagram** (o próprio sistema modelado nele mesmo, com os três níveis). Use contas diferentes para avaliadores diferentes: dois editando o mesmo projeto ao mesmo tempo acionam a proteção entre abas (passo 2.7).
- **Navegador:** Chrome, Edge ou Firefox, em tela de 1280×720 ou maior.
- **Se preferir criar uma conta:** o cadastro pede a confirmação por e-mail (o link chega em poucos segundos; confira o spam).

## 1. Conta (RF01–RF03)

| Passo | O que fazer | O que deve acontecer |
|---|---|---|
| 1.1 | Na página inicial, **Entrar** com uma conta de demonstração | Abre o painel **Meus projetos**, com o projeto C4Diagram |
| 1.2 | Saia (menu com o seu nome, no canto superior direito → **Sair**) e tente entrar com a senha errada | "E-mail ou senha inválidos." A mensagem não diz se o e-mail existe |
| 1.3 | *(Opcional)* **Criar conta** com um e-mail seu | Mensagem pedindo a confirmação; o link do e-mail confirma a conta e já entra nela |
| 1.4 | *(Opcional)* **Esqueci a senha** com o e-mail da conta criada | Chega um link de redefinição, válido por 10 minutos |

## 2. Modelagem (RF04–RF14, RF17–RF19, RF22, RF23)

| Passo | O que fazer | O que deve acontecer |
|---|---|---|
| 2.1 | Abra o projeto **C4Diagram** | O editor abre no nível de Contexto, com o diagrama e a legenda |
| 2.2 | Troque entre as abas **Contexto**, **Container** e **Componente** | Cada nível tem o seu diagrama; a fronteira tracejada mostra o que o nível detalha |
| 2.3 | No nível **Contexto**, olhe a paleta **Elementos** e depois troque para **Componente** | A paleta muda: cada nível só oferece os elementos permitidos no C4 (RN08) |
| 2.4 | No nível **Container**, arraste um **Sistema externo** para o canvas, sem ligá-lo a nada | Em até 1 segundo, **Assistente → Validação** mostra avisos (elemento sem relação; ausente do diagrama de Contexto) e o elemento ganha um marcador |
| 2.5 | Clique duas vezes no elemento novo, dê um nome e uma descrição; depois ligue-o a outro elemento puxando de uma alça | Os avisos correspondentes somem da Validação |
| 2.6 | Use **Desfazer** e **Refazer** (barra superior, ou Ctrl+Z / Ctrl+Y) | A edição volta e é reaplicada |
| 2.7 | Observe o check verde na barra superior | O salvamento é automático, 2 s após a última mudança. Recarregue a página: nada se perde |
| 2.8 | Na barra de baixo, clique em **Modo textual** (ícone `<>`) | O nível aparece em texto, no estilo C4-PlantUML. Acrescente uma linha, por exemplo `Pessoa(admin, "Administrador", "Gerencia o sistema")`, e clique em **Aplicar ao canvas** |
| 2.9 | Menu de engrenagem (⚙) → **Exportar imagem** | Baixa o nível em PNG ou PDF, com título e legenda |
| 2.10 | Volte a **Meus projetos** → **Novo projeto** | O projeto é criado e o editor abre com o canvas vazio; em **Assistente → Sugestões**, a IA pode propor um ponto de partida a partir de uma descrição do sistema |
| 2.11 | No painel, **Criar projeto de exemplo** | Cria a "Loja Online (exemplo)", um projeto completo para explorar |

## 3. Assistência por IA e compartilhamento (RF15, RF16, RF24)

| Passo | O que fazer | O que deve acontecer |
|---|---|---|
| 3.1 | No projeto C4Diagram, nível **Container**: **Assistente → Sugestões → Sugerir melhorias** | Em cerca de 10 s aparecem sugestões, cada uma com o motivo. Todas já passaram pelo motor de validação |
| 3.2 | Aplique uma sugestão no canvas (por exemplo, adicionando o elemento sugerido) | O item da sugestão é marcado como **Feito**. A IA nunca altera o diagrama sozinha |
| 3.3 | *(Opcional)* **Análise aprofundada** | Revisão mais completa, com o modelo Claude Opus (até 90 s) |
| 3.4 | Menu de engrenagem (⚙) → **Compartilhar** → **Criar link** → **Copiar** | Gera o link de visualização do projeto |
| 3.5 | Abra o link com **outra conta** de demonstração (ou numa janela anônima, entrando com ela) | O projeto abre só para leitura: três níveis, zoom, legenda e os detalhes de cada elemento, sem edição |
| 3.6 | De volta à primeira conta: **Compartilhar → Revogar link** | O link deixa de abrir o projeto |
| 3.7 | Menu de engrenagem (⚙) → **Exportar projeto** | Baixa o `.json` com os três níveis; **Importar projeto**, no painel, cria uma cópia a partir dele |

## Limites que podem aparecer

- **IA:** 20 pedidos de sugestões e 3 análises aprofundadas por conta por dia, e um teto de gasto do sistema inteiro. Se aparecer "volte amanhã", use outra conta.
- **Login:** 10 senhas erradas bloqueiam a conta por 5 minutos.
- **Conflito entre abas:** com o mesmo projeto aberto em duas abas, a aba desatualizada avisa antes de sobrescrever e deixa escolher qual versão fica.

## Onde ver o que está por trás

- [Arquitetura](Arquitetura), [Validação C4](Guia-Validacao-C4), [Assistência por IA](Guia-Assistencia-IA) e [Segurança](Guia-Seguranca)
- [Evidências de testes, CI/CD e monitoramento](Evidencias)
