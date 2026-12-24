# スマホで最初の返信を受け取る

出かける前に、スマホのメッセージが目的のプロジェクトに届くか試しましょう。パソコンは 1 台で十分です。役割やフローの設定は不要です。

[SailorBridge](README.md) · [スマホにインストール](install-the-app.md) · [困ったとき](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](../zh-CN/AGENTS.md) · [日本語](AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](../es/AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## マシンを接続

1. 自分で管理する Mac または Linux に Git を入れます。[登録画面](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=phone-control-guide)で空いている無料の数字の船長 ID を選び、出かける前にスマホでも同じ ID でログインします。
2. パソコンで[ペアリング画面](https://app.sailorbridge.com/hosts/pairing)を開き、インストールコマンドをその端末で実行します。表示された 8 文字を画面に入力し、 **ペアリング** を選びます。
3. 名前と OS、注意事項を確認します。アシスタントは `sail` を動かすユーザーの権限でファイルを変更できます。同意したら **マシンの承認** を選びます。クライアントの接続を待ち、 **マシン** で **オンライン** を確認します。

パソコンをスリープさせず、ネット接続と `sail` の起動を保ってください。

## プロジェクトを始める

**プロジェクトを始める** を選び、このパソコンで次のどちらかを選びます。

- アクティブなペインで Codex、Claude Code、Antigravity CLI、OpenCode、GitHub Copilot CLI のいずれかが動いている tmux ウィンドウを指定します。SailorBridge でのモデル選択や利用枠の確認はありません。新しく始めるならプロジェクトのフォルダで `tmux new -s shop` を実行し、中で OpenCode などを起動して一覧を更新します。
  アクティブなペインとフォルダを確認し、tmux とアシスタントは起動したままにします。
- 直接使う場合は、そのパソコンでログイン済みの Claude Code、Codex、Antigravity CLI（AGY）のいずれかを確認し、 **フォルダから始める** を選びます。最近使ったフォルダを選ぶか、そこで `pwd` を実行して表示されたフルパスを入力します。

## 最初の返信まで

プロジェクト名を確認して **チャットを始める** を選びます。スマホの **チャット** でプロジェクトを開き、そのまま質問を送ります。

> 今どのパソコンのどのフォルダにいる？ 何も変更しないで。

返信のパソコン名を **マシン** の表示と、パスを目的のフォルダで実行した `pwd` の結果と照合します。違っていたら作業を頼む前に宛先とフォルダを確認します。

tmux ウィンドウを選んだ場合は、最初の返信で接続を確認できます。返事がなければ **ライブ端末** で許可待ちか確認し、内容の分かる操作だけを許可してください。

## 困ったとき

コードが切れたら `sail login`、オフラインならパソコンで `sail host status` を実行します。

[マシン](machines.md) · [チャット · tmux](chat.md) · [トラブルシューティング](troubleshooting.md)
