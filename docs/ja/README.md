# SailorBridge

帰りの電車に乗ったところで、会社のパソコンの AI が返事待ち。スマホでプロジェクトを開けば、どの AI が待っているか分かります。その場で事情を聞いて返信できます。パソコンを行き来したり、マシン間で SSH を設定したりする必要はありません。

[ログインせずに試す](https://www.sailorbridge.com/?lang=ja) · [自分のパソコンから最初の返信を受け取る](AGENTS.md)

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [日本語](README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (BR)](../pt-BR/README.md) · [Bahasa Indonesia](../id/README.md) · [हिन्दी](../hi/README.md)

シミュレーションで **P** をタップ。Codex によるとログインテストは 20 件中 19 件合格。期限切れのリンクでもログインできてしまいます。**修正して再テスト** を選び、終わったら **T** で確認。この例では全 20 件が合格し、リリースはしていません。

<p align="center"><a href="https://www.sailorbridge.com/?lang=ja"><img src="../images/gh-progress-ja.png" alt="Linux の Codex がログインテスト 19/20 合格と報告し、期限切れリンクの修正と再テストを提案するデモ" width="316" /></a></p>

## 外出先で続きが気になったら

[チャットで進捗を聞く](chat.md)ほか、**ライブ端末** で出力を見ながらウィンドウに直接キーを送れます。[スマホから返信して AI キーボードをカスタマイズ · 28 秒・英語](https://www.sailorbridge.com/landing/demo/away-preview.mp4)

Mac の Codex に変更点を聞き、同じチャットで `@` から Linux サーバーの Claude Code のウィンドウを選び、失敗したケースの確認を頼みます。[パソコンを追加する](teams.md) · [複数のマシンに指示を出す · 28 秒・英語](https://www.sailorbridge.com/landing/demo/together-preview.mp4)

[契約中のアカウントの利用枠を確認](engine-accounts-and-pacing.md)。対応するヘッドレスアカウントでは残量とリセット時刻を確認し、自分用に枠を残せます。枠の合算や移動はできません。[ヘッドレスの利用枠を見る · 28 秒・英語](https://www.sailorbridge.com/landing/demo/quota-preview.mp4)

## まずはパソコン 1 台から

[登録](https://app.sailorbridge.com/register) · [スマホにインストール](install-the-app.md) · [困ったとき](troubleshooting.md)

1. Mac または Linux で[ペアリング画面](https://app.sailorbridge.com/hosts/pairing)のコマンドを実行し、表示されたコードを入力します。パソコンを確認して承認します。
2. **プロジェクトを始める** を選びます。
   - アクティブなペインで Codex、Claude Code、Antigravity CLI、OpenCode、GitHub Copilot CLI のいずれかが動いている tmux ウィンドウを指定します。SailorBridge でのモデル選択や利用枠の確認はありません。
   - そのパソコンで Claude Code、Codex、Antigravity CLI（AGY）にログイン済みなら、該当するアカウントで **フォルダから始める** も選べます。
3. **チャットを始める** をタップ。スマホで同じアカウントの **チャット** を開き、パソコン名とフォルダを聞いてみましょう。役割の設定は不要です。

パソコンをスリープさせず、ネット接続と `sail` の起動を保ってください。

このリポジトリでは SailorBridge の使い方を案内し、質問や不具合報告を受け付けています。

- [接続を調べる](machines.md) · [コマンドを探す](commands.md) · [スマホのデモを見る](https://www.sailorbridge.com/?lang=ja#videos)
- [決定事項を覚えてもらう](team-memory.md) · [定時に質問する](flows-and-scheduled-events.md)
- [独立したレビューを依頼する](roles-and-rules.md) · [納品内容を確認する](jobs.md)
- [アカウントを守る](account-and-security.md) · [プランと請求を確認する](plans-and-billing.md) · [公式インストールページ](https://www.sailorbridge.com/install)

[料金](https://www.sailorbridge.com/#pricing) · [利用規約](https://www.sailorbridge.com/terms.html) · [プライバシーポリシー](https://www.sailorbridge.com/privacy.html) · [返金ポリシー](https://www.sailorbridge.com/refund.html)

[セキュリティの問題を非公開で報告](../../SECURITY.md) · [アカウント・支払いについて非公開で問い合わせる](https://www.sailorbridge.com/contact)
