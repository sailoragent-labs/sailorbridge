[← SailorBridge](README.md)

# Projetos

Abra um projeto existente em **Conversas**. Para criar outro, toque em **+** no alto da lista.

[Primeira resposta](AGENTS.md)

Toque em **Iniciar um projeto**. Se o OpenCode ou outra ferramenta de linha de comando já estiver rodando no tmux, escolha a janela para continuar com a mesma ferramenta e pasta.

Para conectar diretamente, escolha **Começar por uma pasta** com uma conta do Claude Code, Codex ou Antigravity CLI (AGY) já conectada nesse computador. Escolha uma pasta recente ou informe o caminho completo que `pwd` mostra nessa pasta.

## Outro computador

Na mesma conversa, abra **Detalhes** → **Adicionar computador a este projeto**. Selecione ou pareie o segundo computador. Escolha a janela em uso, confira a pasta e confirme. Se usar **Adicionar sem janela**, verifique o caminho local.

A nova janela começa no modo manual. Use `@` para selecioná-la. Prepare os arquivos e o acesso ao Git em cada computador. Compartilhar a conversa não clona o repositório nem sincroniza arquivos ou versões.

[Máquinas](machines.md)

## Destino

**Detalhes** → **Personalizar projeto** → **Destino**

Em projetos novos, **Branch** vem selecionado. Confira e mescle o branch de cada tarefa. **Mescla automática** tenta atualizar o branch principal remoto. Veja o branch usado ou o commit local no relatório.

A mudança vale a partir da próxima tarefa aceita. Se o envio falhar, o trabalho fica nesse computador. Leia o relatório antes de tentar de novo.

**Tarefas** → **Relatório de entrega**

[Tarefas](jobs.md) · [Escrever e revisar](roles-and-rules.md) · [Conversas · tmux](chat.md)

## Distribuição

**Detalhes** → **Personalizar projeto** → **Funções do projeto**

- Em **Funções do projeto**, **Distribuição** controla o trabalho novo. Selecione **Pausada** para reter as tarefas na fila enquanto as tarefas em andamento continuam. Selecione **Normal** para que as máquinas voltem a pegar tarefas da fila.

**Personalizar configurações de tarefas**

- **Trabalhos simultâneos** usa **Sem limite** como padrão, portanto vale o limite de simultaneidade da sua conta. Selecione **Definir um número** para limitar quantas tarefas deste projeto podem rodar. A redução do número entra em vigor à medida que as tarefas em execução terminam.
