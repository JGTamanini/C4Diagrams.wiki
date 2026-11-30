# Casos de Uso

Os casos de uso do [RFC 2.2](../blob/main/RFC/capitulo-2/2.2-casos-de-uso.md), descritos como o usuário faz cada um no app em produção ([c4diagrams.com.br](https://c4diagrams.com.br)).

![Diagrama de casos de uso](https://raw.githubusercontent.com/JGTamanini/C4Diagrams/main/RFC/assets/figura-6-casos-de-uso.png)

O ator é o **usuário**: estudante ou desenvolvedor que quer modelar uma arquitetura no padrão C4. Quem recebe um link de visualização também é um usuário, com uma conta própria.

## Conta

### UC01: Criar conta (RF01)
1. Na página inicial, **Criar conta**: nome, e-mail e senha (8 ou mais caracteres, com minúscula, maiúscula e símbolo).
2. O sistema envia um e-mail com o link de confirmação, válido por 24 horas.
3. Ao abrir o link, a conta é confirmada e a pessoa já entra. Se a aba do cadastro ainda estiver aberta, ela segue sozinha para os projetos.

**Alternativos:** o e-mail já tem conta (o sistema avisa); o e-mail não chegou (botão **Reenviar**, com intervalo mínimo de 60 s); o link venceu (pedir outro).

### UC02: Autenticar (RF02)
1. **Entrar** com e-mail e senha.
2. A sessão vale por 7 dias. Quem chegou por um link (por exemplo, de visualização) volta para ele depois de entrar.

**Alternativos:** e-mail ou senha errados (mesma mensagem nos dois casos, para não revelar quais e-mails têm conta); 10 senhas erradas bloqueiam a conta por 5 minutos; e-mail ainda não confirmado (o login oferece reenviar o link).

### Recuperar a senha (RF03)
1. **Esqueci a senha** → informar o e-mail.
2. Abrir o link recebido (válido por 10 minutos) e definir a nova senha.

### Excluir a conta
No menu da conta, **Excluir conta** → confirmar → digitar a senha. Projetos e diagramas são apagados junto.

## Projetos

### UC03: Criar projeto (RF04)
No painel de projetos, **Novo projeto** → nome (obrigatório) e descrição → o editor abre direto no projeto novo. Também dá para **Criar projeto de exemplo** (RF15) ou **Importar projeto** de um arquivo `.json` (RF21).

### UC09: Visualizar projetos (RF07)
O painel lista os projetos da pessoa, do editado mais recentemente para o mais antigo. Clicar no card abre o editor.

### Editar e UC10: Excluir projeto (RF05, RF06)
No card do projeto: o lápis edita nome e descrição; a lixeira exclui, depois de confirmar. Excluir apaga os diagramas dos três níveis.

## Diagramação

### UC04: Editar diagrama (RF08–RF11, RF22)
1. Arrastar um elemento da **paleta** para o canvas. A paleta só mostra os elementos permitidos no nível aberto.
2. Ligar dois elementos puxando de uma alça para a outra.
3. Clicar duas vezes num elemento para editar título, descrição, tecnologia e relações.
4. Mover, selecionar vários, copiar e colar (Ctrl+C / Ctrl+V), desfazer e refazer (Ctrl+Z / Ctrl+Y).

**Alternativa textual (RF19):** o botão de **modo textual** abre o nível em texto, na sintaxe do C4-PlantUML. Ao aplicar, o que é novo entra no canvas e o que mudou é atualizado; nada é excluído.

### UC05: Alternar níveis (RF12, RF13)
As abas **Contexto**, **Container** e **Componente** trocam o nível. No modal de um elemento, **Detalhar** escolhe qual sistema (ou container) o nível seguinte detalha; ele aparece com a fronteira tracejada.

### UC07: Salvar (RNF08)
O salvamento é **automático**, 2 segundos depois da última alteração; o check verde na barra confirma. Ctrl+S salva na hora. Com o projeto aberto em duas abas, uma não apaga o que a outra salvou: a aba desatualizada avisa e deixa escolher qual versão fica.

### Validação (RF17)
O painel **Assistente → Validação** confere o diagrama enquanto a pessoa desenha. **Erros** (elemento fora do nível, relação repetida) impedem o salvamento; **avisos** orientam sem bloquear. Clicar num item centraliza o elemento no canvas. Detalhes em [Validação C4](Guia-Validacao-C4).

### UC06: Usar a assistência inteligente (RF16)
1. **Assistente → Sugestões**.
2. Nível vazio: descrever o sistema e pedir um **ponto de partida**. Nível com elementos: **Sugerir melhorias**, ou **Análise aprofundada** para uma revisão mais completa.
3. Cada sugestão traz o motivo e funciona como um item de checklist: a pessoa faz a mudança no canvas, e o item é marcado como **Feito** quando ela aparece no diagrama. **Ver no diagrama** centraliza o elemento citado; **Ignorar** descarta a sugestão. A IA nunca altera o diagrama sozinha (RN12).

Há um limite diário por pessoa (20 pedidos de sugestões e 3 análises aprofundadas). Detalhes em [Assistência por IA](Guia-Assistencia-IA).

### UC08: Exportar (RF18, RF21)
- **Imagem:** menu → **Exportar imagem** → PNG ou PDF, com o título e a legenda, recortada no conteúdo ou na área toda.
- **Projeto:** menu → **Exportar projeto** → arquivo `.json` com os três níveis, que pode ser versionado no Git e importado depois como um projeto novo.

### Compartilhar por link (RF24)
1. Menu → **Compartilhar** → gerar o link.
2. Quem abre o link (com uma conta) vê os três níveis com zoom, legenda e detalhes de cada elemento, sem poder editar.
3. O dono pode **gerar um link novo** (o anterior para de funcionar) ou **revogar**.
