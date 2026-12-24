[English](../machines.md) · [简体中文](../zh-CN/machines.md) · [日本語](../ja/machines.md) · [한국어](../ko/machines.md) · [Deutsch](../de/machines.md) · [Français](../fr/machines.md) · [Español](../es/machines.md) · [Português (BR)](machines.md) · [Bahasa Indonesia](../id/machines.md) · [हिन्दी](../hi/machines.md)

[← SailorBridge](README.md)

# Máquinas

Vai sair? Abra **Máquinas** no celular e veja se o computador que roda o assistente está **On-line**.

[Primeira resposta](AGENTS.md)

Mantenha o computador ligado, sem entrar em repouso, com acesso à rede e o `sail` em execução.

## Instale e pareie uma máquina

Git · `git --version`

1. Use um Mac ou computador Linux sob seu controle, com Git instalado. No [cadastro](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-machine-guide), escolha um ID do capitão numérico, gratuito e disponível. Antes de sair, entre também no celular com o mesmo ID.
2. Abra a [página de pareamento](https://app.sailorbridge.com/hosts/pairing) no computador. Copie o comando de instalação e execute no terminal. Digite na página os oito caracteres exibidos e toque em **Parear**.
3. Confira o nome e o sistema e leia o aviso. Os assistentes podem alterar arquivos com as permissões de quem executa o `sail`. Se estiver tudo certo e você concordar, toque em **Aprovar máquina**. Aguarde a conexão do cliente e confira o estado **On-line** em **Máquinas**.

[Guia de isolamento](https://www.sailorbridge.com/isolation.html)

## Confira a conexão ou pareie mais máquinas

Abra uma máquina em **Máquinas** para ver nome, plataforma, **Última conexão**, **Pareada em** e **Versão do cliente**. Você pode editar o nome nessa tela para facilitar a identificação das máquinas. Na própria máquina, execute `sail host status` para conferir o pareamento, a conexão e o estado do serviço e localizar o log local.

[Outro computador](teams.md)

## Atualize ou repare a instalação

As atualizações automáticas vêm ativadas. Depois de verificar uma atualização, o serviço reinicia e retoma o trabalho local. As etapas concluídas são mantidas. Uma etapa local interrompida pode ser executada novamente. Para atualizar manualmente, execute `sail upgrade` na máquina. O comando informa se instalou uma atualização, se a versão já era a atual ou se ocorreu um erro. Execute `sail --version` para conferir a versão instalada.

Se precisar restaurar o serviço, execute `sail login`. No mesmo endereço, ele reinstala e reinicia o serviço com as credenciais existentes. Se essas credenciais forem recusadas e a máquina ainda estiver cadastrada, o comando inicia um pareamento de reparo. O navegador mostra **Parear novamente uma máquina existente** e identifica a máquina que será substituída. Confira os detalhes e aprove o novo código. A máquina mantém seus projetos. Para a recuperação de senha, a data de pareamento passa a contar do recebimento das novas credenciais.

## Desative ou desinstale uma máquina

Para parar de usar uma máquina em toda a conta, abra o menu da linha da máquina em **Máquinas**, selecione **Excluir** e confirme. As credenciais da máquina são revogadas. Ela sai de seus projetos e para de trabalhar ao receber o aviso, imediatamente se estiver conectada ou na próxima conexão. As cópias de trabalho locais são mantidas. Para voltar a usá-la, execute `sail login` nela, aprove o novo pareamento e adicione-a aos projetos que precisam dela.

Para remover a instalação do computador, salve primeiro o trabalho que precisa manter das cópias de trabalho do SailorBridge. Execute `sail uninstall` nessa máquina. O comando para o serviço e remove `sail`, a definição do serviço, a entrada de caminho no shell criada pelo instalador e todo o diretório `~/.sailorbridge/`. Isso inclui credenciais, cadastros de contas, logs, registros de conversas locais, cópias de trabalho e a cópia de segurança de `sail`. Seus diretórios de projeto e de login do motor são mantidos. Para instalar novamente, use o comando em **Parear nova máquina**.

## Se algo der errado

- Se o código expirar, execute `sail login` para gerar outro. Se aparecer outra máquina, confira o código de emparelhamento no terminal da máquina que você quer parear e digite-o de novo. Após a aprovação, você pode selecionar **Cancelar pareamento** até que a máquina receba suas credenciais. Se o pareamento foi aprovado mas a máquina não se conectou em 10 minutos, execute `sail host status` e depois `sail login` para se reconectar.
- Se uma máquina ficar off-line inesperadamente, confira a rede e o serviço com `sail host status`. O prazo padrão para considerar a máquina off-line é de 90 segundos. A notificação aparece somente depois de 10 minutos off-line e desaparece quando a máquina volta.
- Se uma atualização falhar, abra a máquina para ler o motivo e execute o comando de reparo exibido como o usuário que instalou `sail`. Se a cópia de segurança local não puder ser usada, use o comando de instalação da página de pareamento.
- Se a máquina informar que a identidade do servidor mudou, ela recusa a conexão. Use `sail host status --trust` para consultar a impressão digital salva na máquina. Se a mudança de identidade era esperada, execute `sail login`, confira a nova impressão digital no terminal e aprove um novo pareamento.
- Se `sail login` informar `origin_mismatch`, siga o procedimento de desinstalação acima antes de trocar de endereço. Depois, copie o comando de instalação da página **Máquinas** do aplicativo que você quer usar. Credenciais locais de pareamento ilegíveis também exigem desinstalação e novo pareamento.
- Se `sail uninstall` informar que o serviço não conseguiu confirmar a desativação, os arquivos locais já foram removidos. Abra **Máquinas** e desative a máquina na lista.
