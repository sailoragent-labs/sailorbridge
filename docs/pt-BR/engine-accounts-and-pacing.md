[← SailorBridge](README.md)

# Cota e contas

Quer guardar parte da cota da sua assinatura para usar à noite? Abra **Conversas** → **Cota** e compare as contas.

Confira a conta, o computador, os limites de curto prazo e semanais, o horário da leitura e a próxima renovação. Uma conta ativa pode estar sem cota.

Só as contas headless compatíveis podem mostrar o saldo, a próxima renovação e o **Limite de reserva**. Defina uma reserva na conta que vai usar. Não dá para juntar cotas nem transferi-las entre contas.

Uma janela registrada do tmux usa a ferramenta e o login do painel ativo. O SailorBridge não escolhe modelo nem consulta a cota dessa janela. Confira o consumo na própria ferramenta.

## Encontre ou adicione uma conta

O assistente não aparece? Entre na conta no computador e confira com `sail account list`. Se usar OpenCode, abra no tmux e atualize a lista de janelas.

- Claude Code — `claude --version` · `claude auth login`
- Codex — `codex --version` · `codex login`
- Antigravity CLI (AGY) — `agy login`

Para adicionar outro login, entre no motor usando um diretório de conta separado. Execute `sail account add <name> <directory>` com esse diretório e um nome de 1–64 caracteres, único na máquina, sem espaços nem barras. Por exemplo, se seu segundo login estiver nesse diretório, execute `sail account add work "$HOME/codex-work"`. A próxima leitura de cota detecta a conta sem precisar reiniciar.

## Use um endpoint compatível com Claude

Para um provedor como DeepSeek ou GLM, configure um diretório separado para a conta do Claude Code na sua máquina. No `settings.json` desse diretório, informe a URL base do provedor em `env.ANTHROPIC_BASE_URL` e a credencial em `env.ANTHROPIC_API_KEY` ou `env.ANTHROPIC_AUTH_TOKEN`. No mesmo objeto `env`, defina `ANTHROPIC_MODEL` com o nome do modelo do provedor. Você pode mapear separadamente as famílias Opus, Sonnet e Haiku com `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` e `ANTHROPIC_DEFAULT_HAIKU_MODEL`.

Execute `sail account add <name> <directory>` com o nome e o caminho que você escolheu. A conta funciona por meio do Claude Code. Abra **Modelos disponíveis** para ver os nomes de modelo lidos no diretório. Os modelos do endpoint usam esses mapeamentos e não têm ajuste de esforço. Os detalhes da tarefa mostram o modelo que realmente foi usado.

## Configure uma conta GLM, DeepSeek ou Kimi usando um modelo

`sail account create` grava um arquivo local de configuração do Claude Code com o endpoint do provedor, sugestões de modelos para os níveis alto, médio e baixo, e um valor provisório para a chave. O comando não pede, lê nem envia sua chave e não cadastra a conta.

Para configurar o GLM, execute o comando a seguir na máquina em que quer usar a conta.

```sh
sail account create glm
```

Abra o arquivo em um editor de texto como `nano`.

```sh
nano ~/.sailorbridge/account-templates/glm/settings.json
```

Substitua `REPLACE_WITH_YOUR_API_KEY` pela sua chave do GLM, mantenha as aspas e salve o arquivo. Cadastre o diretório com um nome à sua escolha. Neste exemplo, o nome é `glm`. Ele deve ser único nesta máquina, ter 1–64 caracteres e não conter espaços em branco nem `/`.

```sh
sail account add glm ~/.sailorbridge/account-templates/glm
sail account list
```

Para DeepSeek ou Kimi, comece com o comando do provedor. Abra o arquivo `settings.json` no caminho exibido e substitua o valor provisório pela sua chave do provedor. Use o comando `sail account add` exibido com o nome escolhido e confira com `sail account list`.

| Comando do modelo | Endpoint no arquivo | Modelos propostos na saída |
| --- | --- | --- |
| `sail account create deepseek` | `https://api.deepseek.com/anthropic` | O nível alto usa `deepseek-v4-pro`. Os níveis médio e baixo compartilham `deepseek-flash`. |
| `sail account create kimi` | `https://api.kimi.com/coding/` | Use uma chave do Kimi Coding Plan. Os três níveis usam `k3.1-pro[1m]`. |

MiniMax exige `--region international` ou `--region china`. GLM, DeepSeek e Kimi recusam `--region`.

## Consulte a cota e reserve uma parte para você

Abra a conta em **Contas**. Confira **Cota**, **Redefinição** e **Leitura** em conjunto. A leitura de uma assinatura pode mostrar uma janela de cinco horas, uma janela semanal ou uma cota semanal para um modelo específico. O Codex informa sua cota semanal padrão. Ler a cota não consome tokens do modelo. Se uma nova leitura falhar, a última leitura bem-sucedida pode continuar aparecendo por até uma hora, marcada como antiga. A ausência de leitura tem um motivo e ainda pode permitir que a conta receba trabalho.

- **Habilitada** controla novas atribuições para esta conta em todos os seus projetos. Ao desativar a opção, o trabalho em andamento pode terminar.
- **Limite de reserva** reserva uma porcentagem para seu uso. Defina um valor de 0% a 100% em incrementos de 5. Se, em uma janela de mais de um dia, restar apenas essa porcentagem ou menos, os trabalhadores e o **Líder** deixam de usar a conta. Janelas curtas usam toda a cota.
- Para uma conta medida por gastos, defina em **Limite mensal** o máximo que a máquina pode gastar em um mês civil. Isso se aplica ao DeepSeek, por exemplo. O GLM fornece sua própria leitura de cota. Ao atingir o limite, novos trabalhos aguardam até a meia-noite UTC do primeiro dia do mês seguinte, a menos que você aumente o limite. Uma etapa em andamento pode terminar acima dele. Se você cadastrar a mesma conta em várias máquinas, cada uma mede seus próprios gastos. Se aparecer **Custo indisponível**, a contagem de tokens é exibida e o limite não pode ser aplicado.
- **Créditos de Reset** aparecem quando o Claude ou o Codex os informa. Abra um crédito, confira o que ele redefine e quando expira, selecione **Resgatar** e confirme. A opção **Resgatar Reset** na lista de contas usa o crédito elegível que expira primeiro. A máquina onde está a conta realiza a redefinição. Confira o resultado antes de usar outro crédito.

## Funções do projeto

**Detalhes** → **Personalizar projeto** → **Funções do projeto**

As mensagens comuns vão para o **Líder**. Toque nesse botão ao lado do campo de texto para escolher outra conta ou janela registrada. Para conversar, você não precisa definir quem escreve e quem revisa.

[Escrever e revisar](roles-and-rules.md)

## Defina o ritmo de novos trabalhos

**Eu** → **Modo de Ritmo**

**Conforme a Cota** — Espera quando uma conta atinge sua linha de ritmo.

Selecione **Sem Limite** para permitir que todos os projetos peguem novas tarefas sem esperar por esse limite de ritmo. As reservas da conta e o esgotamento das janelas continuam valendo. Se uma conta estiver selecionada para o **Líder** em qualquer projeto e restar menos de 10% em uma janela que abrange a conta inteira, os trabalhadores deixam a conta para as conversas. Você pode voltar a **Conforme a Cota** na mesma página.

## Se algo der errado

- Se o arquivo de modelo já existir, o comando não o sobrescreve e exibe o caminho. Edite esse arquivo e cadastre o diretório.
- Se o comando recusar um diretório, confira o caminho exibido. O diretório deve pertencer ao seu usuário e ter modo `0700` para que somente você possa acessá-lo. Depois de corrigir o proprietário e as permissões, execute novamente o comando do modelo.
- `sail uninstall` remove `~/.sailorbridge/`, incluindo esses arquivos de configuração. Mantenha também uma cópia da sua chave em outro lugar.
- Se o cadastro falhar, siga o comando de login que o terminal mostra para o diretório informado. O diretório deve identificar um único motor. Use `sail account list` para conferir o nome. Para remover um cadastro ou ignorar um login padrão, execute `sail account remove <name>`. As credenciais locais são mantidas. Para voltar a reconhecer um login padrão, execute `sail account restore claude` ou `sail account restore codex`, ou abra **Logins ignorados** na máquina e selecione **Restaurar**.
- Para **Sessão expirada**, entre novamente na máquina indicada. Para **Renovar sessão**, a máquina tenta renovar o login. Para **Rede indisponível**, confira a conexão da máquina. Se o provedor limitar a frequência de solicitações ou estiver indisponível, o sistema tenta novamente após uma espera. Se a conta mostrar **Modelos Ainda Não Lidos** no seletor de modelos, aguarde uma leitura ou escolha uma conta com um modelo detectado.
- Abra **Lista de tarefas** e leia **Por que não está em andamento**. A espera por ritmo mostra um horário estimado. Você pode esperar ou confirmar **Mudar para Sem Limite** para todos os projetos. Uma tarefa que esgotou suas contas utilizáveis espera na mesma máquina e verifica novamente no horário exibido. Entrar na conta ou recuperar cota permite que ela continue automaticamente.
