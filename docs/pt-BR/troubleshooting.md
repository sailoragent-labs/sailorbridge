[English](../troubleshooting.md) · [简体中文](../zh-CN/troubleshooting.md) · [日本語](../ja/troubleshooting.md) · [한국어](../ko/troubleshooting.md) · [Deutsch](../de/troubleshooting.md) · [Français](../fr/troubleshooting.md) · [Español](../es/troubleshooting.md) · [Português (BR)](troubleshooting.md) · [Bahasa Indonesia](../id/troubleshooting.md) · [हिन्दी](../hi/troubleshooting.md)

[← SailorBridge](README.md)

# Solução de problemas

O código expirou? Execute `sail login`. Se estiver offline, verifique a conexão no computador com `sail host status`.

Confira o computador e a pasta na resposta na mesma conversa. A primeira resposta confirma a conexão com o tmux. Se demorar, veja em **Ao vivo** se há um pedido de permissão. Aprove só o que entender.

Se a janela fechou, abra outra sessão do tmux com o mesmo nome na pasta do projeto e inicie a ferramenta. Tente **Ao vivo** → **Reconectar**. Se houver vários painéis, confira o caminho. Só o nome não recupera a conversa da ferramenta.

O assistente não aparece? Entre na conta no computador e confira com `sail account list`. Se usar OpenCode, abra no tmux e atualize a lista de janelas.

**Conversas** → **Cota**

Confira a conta, o computador, os limites de curto prazo e semanais, o horário da leitura e a próxima renovação. Uma conta ativa pode estar sem cota.

[Primeira resposta](AGENTS.md) · [Máquinas](machines.md) · [Cota e contas](engine-accounts-and-pacing.md)

## Recupere o acesso à conta

| O que aparece | O que fazer |
| --- | --- |
| Seu ID do capitão já está em uso ou o limite de cadastros de hoje foi atingido | Tente outro ID disponível. Se o limite diário de cadastros grátis tiver sido atingido, volte amanhã. Para um ID pago, use o **Link de resgate** original para concluir o cadastro. |
| **Confirme que é você** depois de digitar a senha | Use seu autenticador, execute `sail confirm` em uma máquina pareada e digite o código, ou, quando essa opção aparecer, selecione o número exibido em um navegador reconhecido. Use a solicitação de login mais recente. Se ela expirar, entre novamente. |
| Muitas tentativas de login malsucedidas ou um código do autenticador reutilizado | Após 5 falhas em 15 minutos, o bloqueio padrão é de 15 minutos. Aguarde o tempo exibido. Se um código do autenticador já foi usado, espere o próximo. |
| Você esqueceu a senha ou o código de recuperação expirou | Execute `sail recover` no terminal de uma máquina pareada. Selecione **Esqueceu a senha?** e digite o ID do capitão e o código de 8 caracteres que o comando mostra. O código dura 10 minutos e funciona uma vez. Um novo código daquela máquina substitui o anterior. Se as credenciais da máquina forem recusadas, tente outra máquina pareada. Sem uma máquina pareada utilizável, cadastre um novo ID. |
| **Recuperação da conta aguardando aplicação** | Uma máquina pareada há menos de 72 horas exige uma espera de 72 horas, inclusive após um reparo que substituiu suas credenciais. Em um pareamento mais antigo, a verificação em duas etapas ativada há pelo menos 72 horas exige o código do autenticador para recuperação imediata. Sem esse código, envie a solicitação de 72 horas. Aguarde até o horário exibido. Se você não solicitou a recuperação, selecione **Cancelar esta recuperação** em um dispositivo com sessão iniciada. |

## Máquinas

- Se o código de emparelhamento expirar, execute `sail login` para gerar outro. Digite-o em **Parear nova máquina**, selecione **Parear** e confira o nome e os detalhes da máquina que aparece. No primeiro pareamento, leia e aceite o aviso, selecione **Aprovar máquina** e aguarde a conexão.
- Se a máquina não se conectar em 10 minutos, execute `sail host status`. Ele mostra o estado do serviço e o caminho do log. No mesmo endereço, execute `sail login` para restaurar o serviço. Para `origin_mismatch`, se você pretende trocar de endereço, `sail uninstall` remove os dados locais do SailorBridge, incluindo as cópias de trabalho das tarefas. Depois, execute o comando de instalação na página **Máquinas** do aplicativo que você quer usar e pareie novamente.
- Se uma atualização falhar, abra a máquina em **Máquinas** e siga a orientação e o comando de reparo exibidos. Se o download falhar, tente mais tarde com `sail upgrade`. Se a gravação falhar, confira o espaço em disco e use a conta que instalou `sail`.

## Obtenha uma resposta na conversa

- Se a máquina do **Líder** estiver off-line, a conversa do projeto guarda sua mensagem e a entrega quando a máquina se reconectar. Se o projeto não tiver uma máquina utilizável, adicione uma e envie a mensagem de novo.
- Se o motor exigir login, entre na máquina indicada. Se todas as contas utilizáveis pelo **Líder** estiverem sem cota, envie novamente depois do horário de renovação. Se um modelo for recusado, siga a instrução de atualização do motor e tente novamente, ou selecione uma conta e um modelo disponíveis. [Contas de motor e ritmo de trabalho](engine-accounts-and-pacing.md)
- Se sua mensagem tiver sido enviada como resposta a uma pergunta em vez de ir para o **Líder**, responda à pergunta aberta ou selecione **Parar** no cartão dela. Depois, envie a mensagem. Se um cartão de confirmação foi substituído ou já recebeu resposta, confira o cartão ou a tarefa mais recente antes de agir.
- Se um arquivo for recusado, use a conversa do projeto e envie no máximo 4 anexos por mensagem, de até 5 MiB cada. Os tipos aceitos são PNG, JPEG, WebP, PDF, texto simples e Markdown. Se um anexo estiver indisponível, selecione-o novamente. Um arquivo carregado e não enviado expira após 24 horas. Ao atingir o limite de 1 GiB da conta, espere liberar espaço à medida que os arquivos enviados expirarem após 30 dias. Se a mensagem for grande demais, divida o texto em mensagens de até 64 KiB.
- Em uma sessão de agents, se a conta precisar de login ou cota, resolva isso antes de selecionar **Retomar**. Se uma sessão entre projetos atingir o limite de rodadas, o destinatário pode estendê-la por 10 ou 20 rodadas ou selecionar **Rodadas ilimitadas**. Quem iniciou a sessão aguarda o destinatário. [Conversas](chat.md)

## Descubra por que uma tarefa está esperando

Abra a tarefa em **Lista de tarefas**. Leia **Por que não está em andamento** antes de decidir se precisa reiniciar algo.

| O que impede a tarefa de rodar | O que fazer |
| --- | --- |
| O despacho está pausado ou esta tarefa está pausada | Use **Retomar distribuição** para o projeto ou **Retomar** para a tarefa individual. |
| As máquinas estão ocupadas, o projeto atingiu seu limite de tarefas ou o plano atingiu seu limite de agents | O trabalho começa quando uma vaga é liberada. Confira **Trabalhos simultâneos** para o projeto ou **Limite de simultaneidade** em **Assinatura** para sua conta. |
| Escrever e revisar | Para pedir uma revisão independente, abra **Escrever e revisar** na conversa. Escolha quem escreve e outro revisor apto, por exemplo outra janela ou família de modelos. Salve se solicitado. As funções valem para o projeto todo, mesmo em computadores diferentes. |
| A máquina atingiu o limite de ritmo ou esgotou a cota | Aguarde o horário estimado. Para uma espera por ritmo, **Mudar para Sem Limite** altera o ritmo de todos os projetos após a confirmação. Se a cota acabou, a tarefa verifica novamente e continua na mesma máquina quando a cota voltar. |
| A tarefa precisa de uma resposta ou de um pré-requisito | Se a pergunta for para você, selecione **Responder**. Depois de 5 minutos esperando uma resposta, a tarefa libera a vaga. Quando você responder, ela continua assim que a máquina original estiver livre. Se houver um pré-requisito, abra o número de tarefa mostrado e confira o resultado. |
| Uma máquina recusou a tarefa ou deixou de se comunicar | Leia o motivo abaixo da tarefa. Outra máquina elegível pode pegar uma tarefa recusada. Se todas as candidatas recusaram, abra **Nota da máquina** para ver os motivos. Se a máquina em execução perdeu a conexão, ela pode retomar a tarefa se voltar primeiro. Após 30 minutos sem renovar a reserva, outra máquina pode começar do início. |
| **Incompleto** ou **Falhou** | Abra **Relatório de entrega** para ver a última etapa, o motivo e o trabalho mantido. Corrija o problema informado. Use **Continuar**, se disponível, para retomar a mesma tarefa com o trabalho mantido, ou **Refazer** para recomeçar. Se um push falhou, o relatório informa o branch, o commit e o comando de push do trabalho mantido localmente. |

## Corrija um comando, agendamento ou registro de memória

Digite `/` para ver atalhos ativos como `/agent` e `/write-review`. Escolha **Todos os comandos** ou continue digitando o nome.

[Comandos](commands.md) · [Memória do projeto](team-memory.md) · [Fluxos e eventos agendados](flows-and-scheduled-events.md)

- Se um evento agendado for recusado, escolha um horário futuro para um evento único ou um intervalo de 5–720 minutos para um evento recorrente. Um projeto pode ter até 20 eventos. Exclua um evento desnecessário para liberar espaço. Para que um evento único já concluído rode novamente, crie-o de novo. Se um evento mencionar um fluxo desativado ou um número inexistente, corrija a mensagem para a próxima execução. [Fluxos e eventos agendados](flows-and-scheduled-events.md)
- Se uma alteração de memória for recusada, abra **Memória do projeto**. Você pode alterar um registro bloqueado nessa tela. Se outra pessoa o alterou antes, leia o corpo mais recente antes de salvar. Se o espaço para itens fixados estiver cheio, desfixe ou encurte um registro antes de fixar outro. [Memória do projeto](team-memory.md)

## Confira um pagamento que não foi concluído

Se o pagamento estiver pendente, volte à compra original e confira o status antes de pagar novamente. Se a assinatura mostrar **Pagamento falhou**, **Atualizar Forma de Pagamento e Pagar Saldo** abre a página de pagamento para quitar o saldo pendente. [Planos e cobrança](plans-and-billing.md)

## Ajuda

Os relatos são públicos. Omita dados sigilosos, códigos de pareamento, dados de pagamento e código privado. Para contas e pagamentos, fale em particular com o suporte.

[Relatar um erro em inglês](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report.yml) · [Relatar um erro em chinês simplificado](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report_zh.yml) · [Enviar uma sugestão em qualquer idioma](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=suggestion.yml)

[Relatar um problema de segurança em particular](../../SECURITY.md) · [Falar com o suporte em particular sobre contas ou pagamentos](https://www.sailorbridge.com/contact)
