# Receba a primeira resposta no celular

[SailorBridge](README.md) · [Instalar no celular](install-the-app.md) · [Se algo der errado](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](../zh-CN/AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](../es/AGENTS.md) · [Português (BR)](AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## Conectar uma máquina

1. Use um Mac ou computador Linux sob seu controle, com Git instalado. No [cadastro](https://app.sailorbridge.com/register), escolha um ID do capitão numérico, gratuito e disponível. Antes de sair, entre também no celular com o mesmo ID.
2. Abra a [página de pareamento](https://app.sailorbridge.com/hosts/pairing) no computador. Copie o comando de instalação e execute no terminal. Digite na página os oito caracteres exibidos e toque em **Parear**.
3. Confira o nome e o sistema e leia o aviso. Os assistentes podem alterar arquivos com as permissões de quem executa o `sail`. Se estiver tudo certo e você concordar, toque em **Aprovar máquina**. Aguarde a conexão do cliente e confira o estado **Online** em **Máquinas**.

Mantenha o computador ligado, sem entrar em repouso, com acesso à rede e o `sail` em execução.

## Iniciar um projeto

Toque em **Iniciar um projeto** e escolha um dos caminhos neste computador.

- Já usa tmux? Selecione a janela em que o assistente está rodando e confira a pasta. Para abrir uma sessão nova, execute `tmux new -s shop` na pasta do projeto, inicie nela uma ferramenta como OpenCode e atualize a lista.
- Para conectar diretamente, escolha **Começar por uma pasta** com uma conta do Claude Code, Codex ou Antigravity CLI (AGY) já conectada nesse computador. Escolha uma pasta recente ou informe o caminho completo que `pwd` mostra nessa pasta.

## Primeira resposta

Confira o nome do projeto e toque em **Iniciar conversa**. No celular, abra o projeto em **Conversas** e mande uma mensagem comum.

> Em qual computador e pasta do projeto você está trabalhando? Não altere arquivos.

Confira o computador e a pasta na resposta na mesma conversa. A primeira resposta confirma a conexão com o tmux. Se demorar, veja em **Ao vivo** se há um pedido de permissão. Aprove só o que entender.

## Se algo der errado

O código expirou? Execute `sail login`. Se estiver offline, verifique a conexão no computador com `sail host status`.

[Máquinas](machines.md) · [Conversas · tmux](chat.md) · [Solução de problemas](troubleshooting.md)
