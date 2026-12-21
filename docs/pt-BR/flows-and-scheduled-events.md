[← SailorBridge](README.md)

# Fluxos e eventos agendados

Faz a mesma verificação toda sexta-feira? Procure primeiro um fluxo no projeto e depois agende a mensagem para executá-lo.

**Detalhes** → **Personalizar projeto** → **Fluxos do projeto**

Um fluxo dá ao seu projeto uma forma de repetir uma tarefa. Ele tem um nome que você pode digitar na conversa, além de etapas e opções salvas para o projeto. Um evento agendado envia uma mensagem à conversa do projeto no horário que você escolher. A mensagem pode fazer uma pergunta ao líder ou iniciar um fluxo.

## Encontre e execute um fluxo

Digite `/` para ver atalhos ativos como `/agent` e `/write-review`. Escolha **Todos os comandos** ou continue digitando o nome.

Quando você envia um comando de fluxo em segundo plano, o **Líder** normalmente usa a conversa para redigir a descrição da tarefa e colocá-la na fila. Se **Iniciar direto** estiver ativado nesse fluxo, suas palavras passam a ser a descrição e a tarefa entra na fila imediatamente. A opção vem desativada nos fluxos integrados em segundo plano. Se o líder propuser uma tarefa por conta própria, selecione **Sim, Faça** para iniciá-la.

| Fluxo integrado | Quando usar e o que você recebe |
| --- | --- |
| `/ask` | Esclareça uma decisão. Responda a uma pergunta por vez para receber uma descrição dos requisitos. |
| `/plan` | Planeje um trabalho que exige várias tarefas. Leia o plano e o lote proposto, depois selecione **Colocar Todas na Fila**, **Revisar Plano** ou **Agora Não**. O planejamento é uma tarefa que você pode acompanhar. |
| `/agent` | Passe a um trabalhador uma tarefa mecânica ou demorada. Um trabalhador a executa e relata o resultado sem rodada de revisão. |
| `/write-review` | Passe ao projeto uma tarefa de implementação e diga como verificá-la. Um escritor faz o trabalho, as verificações são executadas e o escritor e o revisor examinam o resultado. |
| `/write-flow` e `/edit-flow` | Descreva uma tarefa repetível para criar um fluxo ou diga como um fluxo existente deve mudar. O resultado é salvo para seu projeto. |

## Escrever e revisar

Para pedir uma revisão independente, abra **Escrever e revisar** na conversa. Escolha quem escreve e outro revisor apto, por exemplo outra janela ou família de modelos. Salve se solicitado. As funções valem para o projeto todo, mesmo em computadores diferentes.

Confira o destino e toque em **Preparar solicitação**. Leia o pedido antes de enviar, pois o envio pode autorizar o trabalho na hora.

[Escrever e revisar](roles-and-rules.md)

## Crie ou edite um fluxo do projeto

1. `/write-flow Liste apenas os arquivos Markdown alterados.`
2. Se o escritor precisar de uma decisão, responda à pergunta na conversa. Depois que o fluxo for escrito e verificado, a conversa mostra o nome com que ele foi salvo. Selecione **Ver fluxo** para ler a descrição, as etapas e as opções. O nome fica disponível no menu **Todos os comandos**.
3. Para alterar o fluxo, selecione **Editar no chat** ou envie `/edit-flow <name> <change>`. Diga o que deve mudar e o que deve ficar como está. A edição de um fluxo personalizado substitui a versão do projeto. A edição de um fluxo integrado gera um fluxo personalizado com outro nome. Leia o relatório de entrega para saber quais valores de opções entraram em vigor e quais regras de etapa foram descartadas.

Você também pode alterar as opções de um fluxo na página de detalhes. Se o fluxo seguir instruções salvas, você pode editá-las ali para a próxima execução. Desative **Ativado** para tirar o fluxo do menu do projeto para novas execuções. Tarefas na fila ou em andamento podem terminar. Os dois comandos de criação e edição de fluxos continuam disponíveis.

## Agende uma mensagem

1. **Detalhes** → **Personalizar projeto** → **Eventos agendados** → **+**

   > Resuma as tarefas pendentes.

2. Selecione **Frequência**. Escolha **Uma vez** para uma data e um horário locais futuros, **Todo dia** para um horário diário ou **Dias úteis** para segunda a sexta. Com **A cada alguns minutos**, defina **Intervalo (minutos)** entre 5 e 720. Use **De** e **Até** para limitar as execuções a uma parte do dia.
3. Confira **Fuso horário**, que começa com o fuso do navegador, e salve. A lista mostra a primeira linha da sua mensagem e o próximo horário de execução. A criação do evento autoriza a mensagem. No horário marcado, ela aparece na conversa sob seu nome, marcada como **Agendado**. Cada disparo usa um turno completo do líder.

Os horários seguem o fuso selecionado. Se uma mudança para o horário de verão pular o horário agendado, o evento usa o próximo horário válido. Se o relógio repetir o horário, usa a primeira ocorrência. Um evento de intervalo com janela de horário pula as ocorrências fora dessa janela.

Abra o evento para alterar a mensagem ou o horário. Salvar recalcula a próxima execução. Desative o evento para parar as mensagens futuras e ative-o quando quiser retomar. A reativação começa a contar a partir desse ponto. Após uma interrupção do serviço de agendamento, somente a ocorrência perdida mais recente é enviada. Busque um evento pelo texto ou pelo número exato, como `#6`. Use **Concluído** para encontrar um evento único que já terminou.

## Se algo der errado

- Um projeto pode ter 30 fluxos personalizados. Ao atingir o limite, exclua um fluxo que você não precisa mais antes de criar outro. Se o nome já estiver em uso, edite o fluxo existente ou escolha outro nome. Se uma edição informar que uma regra de etapa descartada é longa demais para o relatório de entrega, encurte ou mova a regra na página do fluxo e tente editar novamente.
- Um projeto pode ter até 20 eventos agendados. Ao atingir o limite, exclua um evento antes de adicionar outro. Se um evento único já foi executado, crie outro para repeti-lo. Use um horário futuro e um intervalo dentro da faixa indicada acima.
- Se uma mensagem agendada mencionar um fluxo ausente ou desativado, ou um item numerado que não existe, a ocorrência é consumida. Corrija a mensagem ou ative o fluxo antes da próxima ocorrência. Se um fluxo interativo agendado informar que outro está em andamento, ele espera um disparo posterior.
