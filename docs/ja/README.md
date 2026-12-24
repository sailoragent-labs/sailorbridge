# SailorBridge — スマホで AI チームを指揮する

**もっと AI を。もっと自由に。**

Codex が修正し、Claude Code が不具合を発見。そのたびに指摘をコピペしていませんか？

**AI エージェントにチームを任せる。** AI リーダーが作業を割り振り、別のエージェントにレビューを依頼します。進捗の確認も判断もスマホから。

[ログインせずに試す](https://www.sailorbridge.com/?lang=ja&utm_source=github&utm_campaign=multi-agent-readme#coding) · [自分のパソコンから最初の返信を受け取る](AGENTS.md) · [無料のテンプレート（英語）](../../playbooks/README.md) · [活用ガイド（英語）](https://www.sailorbridge.com/guides.html?utm_source=github&utm_medium=referral&utm_campaign=multi-agent-readme)

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [日本語](README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (BR)](../pt-BR/README.md) · [Bahasa Indonesia](../id/README.md) · [हिन्दी](../hi/README.md)

## AI チームのデモを 3 つ試す

- [**開発**](https://www.sailorbridge.com/?lang=ja&utm_source=github&utm_campaign=multi-agent-readme#coding) ログインテストが 1 件失敗。リリース前に修正と再テストを依頼します。 **P** → **修正して再テスト** → **T**
- [**映画制作**](https://www.sailorbridge.com/?lang=ja&utm_source=github&utm_campaign=multi-agent-readme#film) 予告編が 8 秒オーバー。チームが尺を調整し、字幕を合わせて、Codex Desktop のプレビューで YouTube の下書きを用意します。
- [**株式分析**](https://www.sailorbridge.com/?lang=ja&utm_source=github&utm_campaign=multi-agent-readme#investing) 売上は増えたのに営業キャッシュフローは減少。分析を見て、様子を見るか模擬注文を確認するか決めます。

すべてブラウザ内のシミュレーションです。コードのデプロイ、動画の公開、実際の発注は行いません。

<p align="center"><a href="https://www.sailorbridge.com/?lang=ja&utm_source=github&utm_campaign=multi-agent-readme#coding"><img src="../images/gh-progress-ja.png" alt="Linux の Codex がログインテスト 19/20 合格と報告し、期限切れリンクの修正と再テストを提案するデモ" width="316" /></a></p>

## 外出先で続きが気になったら

[チャットで進捗を聞く](chat.md)ほか、**ライブ端末** で出力を見ながらウィンドウに直接キーを送れます。[スマホから返信して AI キーボードをカスタマイズ · 28 秒・英語](https://www.sailorbridge.com/landing/demo/away-preview.mp4)

Mac の Codex に変更点を聞き、同じチャットで `@` から Linux サーバーの Claude Code のウィンドウを選び、失敗したケースの確認を頼みます。[パソコンを追加する](teams.md) · [複数のマシンに指示を出す · 28 秒・英語](https://www.sailorbridge.com/landing/demo/together-preview.mp4)

[契約中のアカウントの利用枠を確認](engine-accounts-and-pacing.md)。対応するヘッドレスアカウントでは残量とリセット時刻を確認し、自分用に枠を残せます。枠の合算や移動はできません。[ヘッドレスの利用枠を見る · 28 秒・英語](https://www.sailorbridge.com/landing/demo/quota-preview.mp4)

## まずはパソコン 1 台から

[登録](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-agent-readme) · [スマホにインストール](install-the-app.md) · [困ったとき](troubleshooting.md)

1. Mac または Linux で[ペアリング画面](https://app.sailorbridge.com/hosts/pairing)のコマンドを実行し、表示されたコードを入力します。パソコンを確認して承認します。
2. **プロジェクトを始める** を選びます。
   - アクティブなペインで Codex、Claude Code、Antigravity CLI、OpenCode、GitHub Copilot CLI のいずれかが動いている tmux ウィンドウを指定します。SailorBridge でのモデル選択や利用枠の確認はありません。
   - そのパソコンで Claude Code、Codex、Antigravity CLI（AGY）にログイン済みなら、該当するアカウントで **フォルダから始める** も選べます。
3. **チャットを始める** をタップ。スマホで同じアカウントの **チャット** を開き、パソコン名とフォルダを聞いてみましょう。役割の設定は不要です。

パソコンをスリープさせず、ネット接続と `sail` の起動を保ってください。

このリポジトリでは SailorBridge の使い方を案内し、質問や不具合報告を受け付けています。

- [接続を調べる](machines.md) · [コマンドを探す](commands.md) · [スマホのデモを見る](https://www.sailorbridge.com/?lang=ja&utm_source=github&utm_campaign=multi-agent-readme#videos)
- [決定事項を覚えてもらう](team-memory.md) · [定時に質問する](flows-and-scheduled-events.md)
- [独立したレビューを依頼する](roles-and-rules.md) · [納品内容を確認する](jobs.md)
- [アカウントを守る](account-and-security.md) · [プランと請求を確認する](plans-and-billing.md) · [公式インストールページ](https://www.sailorbridge.com/install?utm_source=github&utm_campaign=phone-control-readme)

[料金](https://www.sailorbridge.com/?utm_source=github&utm_campaign=multi-agent-readme#pricing) · [利用規約](https://www.sailorbridge.com/terms.html) · [プライバシーポリシー](https://www.sailorbridge.com/privacy.html) · [返金ポリシー](https://www.sailorbridge.com/refund.html)

[セキュリティの問題を非公開で報告](../../SECURITY.md) · [アカウント・支払いについて非公開で問い合わせる](https://www.sailorbridge.com/contact)
