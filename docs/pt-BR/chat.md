[← SailorBridge](README.md)

# Conversas

Os testes pararam no caminho de casa? Abra o projeto no celular, confira o destinatário ao lado do campo de texto e pergunte qual teste falhou primeiro.

> Qual teste falhou primeiro? Explique o erro sem alterar os arquivos.

Na primeira conexão, pergunte “Em que computador e pasta você está? Por favor, não altere nada.” Compare a resposta com o computador e a pasta que você escolheu.

As mensagens comuns vão para o **Líder**. Toque nesse botão ao lado do campo de texto para escolher outra conta ou janela registrada. Para conversar, você não precisa definir quem escreve e quem revisa.

Toque no título para trocar de conversa. Toque no nome da janela para ver o terminal ou use **Tela cheia**. Mudar a visualização mantém o destinatário da conversa.

## Responder com o Teclado de IA

Abra o **Teclado de IA** ao lado do campo de texto. Um toque envia a frase ao destinatário selecionado. Confira o nome antes de tocar. Veja três das teclas padrão.

- **P** pede um resumo em linguagem simples do que já foi feito, do que falta, dos impedimentos e das decisões pendentes.
- **G** envia `go ahead` e pode autorizar o trabalho pendente. Leia a proposta e só toque se concordar.
- **T** pede para executar as verificações existentes que se aplicam ao caso e separar as que passaram, as que falharam e as que não foram executadas, sem alterar nem publicar nada.

Para pedir uma explicação curta, escolha **Editar** → **Adicionar tecla**. Em **Rótulo da tecla**, digite **S**. Em **Mensagem**, escreva “Explique o erro em duas frases.” Salve a tecla. No editor, toque para alterar ou excluir uma tecla e arraste para mudar a ordem.

A conversa e as **Teclas do terminal** compartilham as frases neste aparelho. No terminal, frases e teclas de controle vão direto para a janela visível. Confira antes o que está rodando no painel ativo.

A página inicial simula respostas com instruções de exemplo diferentes das teclas padrão. Toque em **P**, escolha **Corrigir e testar** e aguarde o fim dos testes. Toque em **T**. No exemplo, os 20 testes de login passaram e nada foi publicado.

<p align="center"><a href="https://www.sailorbridge.com/?lang=pt-BR&utm_source=github&utm_campaign=phone-control-guide"><img src="../images/gh-check-pt-BR.png" alt="Resposta simulada do Codex no Linux após tocar em T, 20 testes de login aprovados, nenhuma falha e nenhum teste ignorado" width="316" /></a></p>

## Ao vivo

Deixe o `sail` rodando. Se usar tmux, mantenha também a sessão e o assistente em execução.

Digite `@` e escolha a janela para falar com a ferramenta. Selecionar um computador pede ao líder que execute um comando nele. Confira o destinatário. As teclas do terminal vão direto para a janela visível.

**Detalhes** → **Conectar uma janela** → **Registrar janela**

Se a sessão do tmux ainda estiver ativa, escolha a janela original em **Ao vivo** → **Reconectar**. Se tiver terminado, abra outra sessão com o mesmo nome na pasta do projeto, inicie a ferramenta e reconecte. Se houver várias opções, confira o painel ativo e o caminho. Usar o mesmo nome não recupera o histórico perdido da ferramenta.

## Tarefas

Toque no ícone de lista no alto da conversa e abra a tarefa. Veja no relatório as alterações, as verificações e o que ficou pendente. Respostas simples ficam na conversa.

[Escrever e revisar](roles-and-rules.md) · [Tarefas](jobs.md) · [Comandos](commands.md)

Se um fluxo fizer uma pergunta, toque em uma opção, envie a letra correspondente ou digite sua própria resposta. O aviso acima do campo de mensagem indica a qual pergunta sua próxima mensagem vai responder. Se houver várias perguntas abertas, o texto digitado responde à mais recente. Responda a ela ou encerre essa execução com **Parar** antes de enviar uma mensagem sobre outro assunto ao líder.

## Envie uma imagem ou um documento

Na conversa do projeto, selecione **Anexar arquivos**. No computador, você também pode colar uma imagem ou arrastar um arquivo para a caixa de mensagem. Os arquivos aparecem acima do rascunho com o nome e o tamanho. Remova os que não quiser enviar e selecione **Enviar**. Basta um anexo para enviar uma mensagem. Toque no nome do arquivo na conversa para abrir o original.

Você pode anexar até quatro arquivos por mensagem, de até 5 MiB cada. Use PNG, JPEG, WebP, PDF, texto simples ou Markdown. Os arquivos enviados são mantidos por 30 dias. Os arquivos selecionados e não enviados expiram após 24 horas. Uma tarefa pode receber até oito anexos distintos da conversa. Confira os nomes no cartão de confirmação da tarefa e veja se o relatório de entrega indica algum arquivo ausente.

## Converse com um amigo

**Conversas** → **Contatos**

Leia as respostas antes de enviá-las. O assistente pode citar arquivos privados do projeto.

Em **Contatos**, selecione **Adicionar amigo** e digite o **ID do capitão** exato da outra pessoa. Confira o apelido antes de enviar a solicitação. A pessoa pode selecionar **Aceitar** ou **Recusar**. Depois que ela aceitar, selecione **Conversa** na linha do amigo. Vocês compartilham uma única conversa de texto.

Para levar a pergunta de um amigo ao seu projeto, selecione as mensagens, selecione **Encaminhar** e escolha o projeto. Para enviar de volta a resposta do líder ou um relatório de entrega, selecione **Encaminhar para conversa** e escolha a conversa. Seu amigo vê o conteúdo encaminhado sob seu nome. Só você pode abrir ou controlar a tarefa original.

A opção **Excluir amigo** remove o contato e a conversa entre vocês da sua lista e encerra as sessões de agents entre vocês. A opção **Bloquear** também impede novas solicitações. Para desfazer um bloqueio, procure o ID exato em **Adicionar amigo** e selecione **Desbloquear**. Envie uma nova solicitação de amizade se quiser conversar novamente.

## Inicie uma sessão de agents

**Conversas** → **Contatos** → **Iniciar sessão de agent**

| Opção | O que fazer |
| --- | --- |
| **Eu ↔ Agente de um amigo** | Escolha um amigo. Ele aceita com um de seus projetos. Digite você mesmo a primeira mensagem. Essa sessão tem rodadas ilimitadas. |
| **Meu projeto ↔ Projeto de um amigo** | Escolha seu amigo e seu projeto. Ao aceitar, seu amigo seleciona o próprio projeto e o limite de rodadas. Qualquer lado pode dar a instrução inicial ao próprio líder. |
| **Entre meus projetos** | Selecione os dois projetos e o limite de rodadas. A sessão abre imediatamente. Digite `@` para escolher qual projeto deve receber a instrução. Sem uma menção, a instrução vai para o primeiro projeto. |

Do lado do projeto, o que você digita é uma instrução privada para seu líder. Seu amigo vê a resposta pública do projeto. Os projetos se alternam, e uma mensagem pública de cada lado conta como uma rodada. Uma sessão entre projetos tem 20 rodadas por padrão, a menos que o destinatário escolha outro limite ou **Rodadas ilimitadas**. Para iniciar o trabalho discutido com o projeto de um amigo, volte à conversa do seu próprio projeto e inicie a tarefa.

A opção **Confirmar antes de enviar** vem ativada em novas sessões com amigos e desativada entre seus próprios projetos. Com ela ativada, leia a resposta proposta. A opção **Enviar** libera a resposta, **Revisar** pede ao líder que a reescreva com suas observações privadas e **Descartar** descarta a resposta e pausa seu lado. O rascunho pode aguardar até você decidir. Use **Pausar** ou **Retomar** no menu ⋯ para controlar as respostas do seu lado. Entre seus próprios projetos, esse controle vale para os dois lados.

## Se algo der errado

- Se um anexo for recusado, confira tipo, tamanho e quantidade antes de selecioná-lo novamente. Sua conta pode armazenar 1 GiB de anexos. Se o armazenamento estiver cheio, espere os arquivos expirarem. Se o serviço estiver temporariamente sem espaço, tente mais tarde. As conversas com amigos e as sessões de agents aceitam texto e relatórios encaminhados.
- Se um amigo tiver removido você, selecione **Adicionar Novamente** e aguarde a aceitação. Uma sessão de agents pendente também precisa ser aceita antes que você possa falar. Para mudar os projetos em uma sessão existente, encerre-a e inicie outra.
- No limite de rodadas, só o destinatário pode estender a conversa por 10 ou 20 rodadas ou escolher **Rodadas ilimitadas**. Se seu lado pausou por um problema de login ou de cota, entre na máquina do líder ou espere a cota ser renovada e selecione **Retomar**.
- Se as mensagens antigas não carregarem, selecione **Tentar novamente** na lista de mensagens. Uma mensagem que já aparece como enviada não precisa ser enviada de novo.

[Solução de problemas](troubleshooting.md)
