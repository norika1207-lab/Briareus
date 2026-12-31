<p align="center"><a href="https://briareus.argonixy.com/ja/"><img src="images/hero-ja.webp" alt="Mac用Briareus：複数のClaudeアカウントを同時に開く" width="100%"></a></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>日本語</b></p>

<h1 align="center">Briareus：1台のMacで複数のClaudeアカウントを同時に使う</h1>

<p align="center">仕事用、個人用、クライアント用。すべてログインしたまま、それぞれ別のウインドウで。<br>Claudeデスクトップ、Claude Code、Codex、Grokに対応。</p>

<p align="center">
<a href="https://github.com/norika1207-lab/Briareus/releases/latest"><img src="images/btn-download-ja.png" height="46" alt="Mac版Briareusをダウンロード"></a>&nbsp;
<a href="https://briareus.argonixy.com/ja/demo.html"><img src="images/btn-try-ja.png" height="46" alt="ブラウザでBriareusを試す"></a>&nbsp;
<a href="https://buy.polar.sh/polar_cl_XXM8cJcVojYN6kgirEtQOX2W1pFQzrQuhmPn40OdYCr"><img src="images/btn-buy-ja.png" height="46" alt="Briareusを買い切りUS$19で購入"></a>
</p>

<p align="center"><sub>7日間無料。キーも登録も不要。macOS 12以降、AppleシリコンとIntelに対応。Appleの公証済み。</sub></p>

## 何をしたいですか？

| やりたいこと | Briareusなら |
|---|---|
| **2つのClaudeアカウントを同時に使う** | 追加して一度ログインすれば、両方のウインドウが開いたまま |
| **ログアウトせずにアカウントを変える** | 別のウインドウをクリックするだけ |
| **クライアントごとにClaudeアカウントを分ける** | フォルダを1つのアカウントに結び付け、ほかからの送信を止めます |
| **Claude Codeのセッションを別アカウントへ移す** | 選んで送るだけ。サブセッションとグループも一緒に |
| **別のMacで続きをする** | 2台を一度ペアリングすれば、遅れているセッションは自動で追いつきます |
| **Claudeの利用枠が勝手に減る原因を調べる** | どのセッションか、自分の指示か自動実行かが分かります |
| **Claude Codeの作業を請求する** | クライアントごとに毎月1ページ。日付、時間、作業内容を出力 |
| **CodexやGrokも複数アカウントで使う** | 同じ手順で追加し、それぞれログイン |

## クライアントごとに1つのClaudeアカウント

<img src="images/guard-ja.webp" alt="違うアカウントからのClaude Codeメッセージは送信前に止まり、正しいアカウントからは送信される" width="100%">

クライアントが自分のClaudeアカウントを用意し、自分の仕事は自分のアカウントで進める。ウインドウを1つ間違えるだけで、取り違えが起きます。

クライアント名、アカウント、フォルダを決めておくと、別のアカウントから送ったClaude Codeのメッセージは送信前に止まります。デスクトップ版でもターミナルでも有効です。

<img src="images/shot-clients.webp" alt="Briareusのクライアント画面：クライアント別のClaude Code作業時間、メッセージ数、利用量" width="100%">

月末にレポートを書き出せば、請求書に添えられるページがクライアントごとにできます。ほかのクライアント、アカウント名、フォルダのパスは載りません。

## Claude Codeのセッションも一緒に移動

<img src="images/shot-sessions.webp" alt="Claude Codeのセッションを別のClaudeアカウントへ移す画面" width="100%">

別のアカウントでログインすると、サイドバーは空のままです。Briareusはセッションを運び、サブセッションの親子関係とグループの順番を保ち、最後に1つずつ確認して、足りないものを一覧にします。両方のアカウントに表示されたままで、移動元には「移動済み」と付きます。

利用枠の保護をオンにすると、1つのセッションを使えるのは同時に1アカウントだけ。開いたままのコピーが、同じ作業で2つのアカウントの枠を減らすことはありません。

## 2台のMacでClaude Codeのセッションを同期

<img src="images/shot-macs.webp" alt="2台のMacの間でClaude Codeのセッションを同期する画面" width="100%">

会社の続きを、家のMacで。コードで一度ペアリングすれば、両方でBriareusを開いている間、遅れているセッションは数分ごとに自動で追いつきます。それ以外は、取り込むものを選びます。取り込む前にディスクの空きを確認し、足りないときは不足分を表示します。

同じセッションの両方に新しい内容がある場合は、どちらも残し、上書きしません。データは暗号化され、サーバーを通さずMac同士で直接やり取りします。

## Claudeの利用枠が何に使われているか

<img src="images/shot-usage.webp" alt="Mac用のClaude利用量モニター：アカウント別の5時間枠と週の枠、自動で動いているセッション" width="100%">

全アカウントの5時間枠と週の枠を1ページとメニューバーで確認できます。その下にはセッションごとの割合が並び、自分の指示、予約された起動、バックグラウンド処理、ほかのセッション、サブエージェントのどれが動かしたかを色で分けます。動き続けているセッションがあれば知らせます。

## すべてのアカウントを1か所に

<img src="images/shot-accounts.webp" alt="複数のClaudeアカウントと残りの利用枠を表示するMacアプリ" width="100%">

名前を入れて追加し、ログインするだけ。Googleログインも正しいアカウントに戻ります。手動で作った2つ目のClaudeがあれば、ファイルを動かさずに引き継ぎます。

## Claude、Codex、Grok

| | Claude | Codex | Grok |
|---|:---:|:---:|:---:|
| 複数アカウントを同時に開く | ✓ | ✓ | ✓ |
| フォルダをアカウントに結び付ける | ✓ | | |
| アカウント間でセッションを移す | ✓ | ✓ | |
| 2台のMacでセッションを同期 | ✓ | ✓ | |
| 1セッションは1アカウントだけ | ✓ | ✓ | |
| セッションごとの利用量 | ✓ | | |

## インストール

[最新版をダウンロード](https://github.com/norika1207-lab/Briareus/releases/latest)し、「アプリケーション」に入れて開くと、試用が始まります。

[Homebrew](https://github.com/norika1207-lab/homebrew-tap)でも入れられます。

```bash
brew install --cask norika1207-lab/tap/briareus
```

新しいバージョンは署名を確認してから自動で入ります。ログイン状態はそのままです。

**価格：** US$19の買い切り。サブスクリプションではありません。アカウント数は無制限、1つのキーで自分のすべてのMacに使えます。[キーを購入](https://buy.polar.sh/polar_cl_XXM8cJcVojYN6kgirEtQOX2W1pFQzrQuhmPn40OdYCr)

## 必要ない場合もあります

ウインドウが2つあれば足りるなら、無料の方法があります。

- [1台のMacで2つのClaudeアカウントを使う](https://briareus.argonixy.com/ja/two-claude-accounts-on-one-mac.html)
- [CLAUDE_CONFIG_DIRの使い方](https://briareus.argonixy.com/ja/claude-config-dir.html)
- [CC SwitchとBriareusの違い](https://briareus.argonixy.com/ja/cc-switch-vs-briareus.html)
- [何もしていないのにClaudeの利用枠が減る理由](https://briareus.argonixy.com/ja/session-charged-twice.html)
- [Claudeアカウント切り替えツールの比較（英語）](docs/claude-account-switchers-compared.md)

## よくある質問

<details open><summary><b>同じMacで2つのClaudeアカウントに同時にログインできますか？</b></summary><br>

できます。アカウントごとにデータのフォルダが分かれ、すべてログインしたまま開いておけます。今使っているClaudeはそのままです。
</details>
<details><summary><b>Claudeのアカウント切り替えツールですか？</b></summary><br>

目的は同じですが、切り替えは不要です。すべてのアカウントが同時に開いていて、メニューバーからどれでも開けます。
</details>
<details><summary><b>Claude Codeで使えますか？</b></summary><br>

使えます。デスクトップ版ではアカウントごとにClaude Codeの設定が分かれます。クライアントのフォルダの確認はターミナルでも働きます。
</details>
<details><summary><b>Claudeの利用枠は増えますか？</b></summary><br>

増えません。各アカウントの枠は提供元が決め、それぞれの規約に従う必要があります。Briareusは使い道を見せ、同じ作業で二重に減るのを防ぎます。
</details>
<details><summary><b>パスワードや会話は送信されますか？</b></summary><br>

送信されません。ログインは公式アプリの中で行い、Macに残ります。認証時に送るのはライセンスキーとそのMacの識別子だけです。
</details>
<details><summary><b>WindowsやLinuxで使えますか？</b></summary><br>

使えません。macOS 12以降だけです。
</details>
<details><summary><b>削除するには？</b></summary><br>

利用量のページで利用枠の保護をオフにし、アプリをゴミ箱に入れます。公式アプリとセッションはそのまま残ります。手順は<a href="https://briareus.argonixy.com/ja/guide.html">使い方ガイド</a>にあります。
</details>

---

<p align="center"><sub>台湾の独立スタジオ<a href="https://argonixy.com/ja/">Argonixy</a>が作っています。古いiMacをほかのコンピューターの画面にする<a href="https://argonixy.com/ja/proteus/">Proteus</a>と、Claude CodeとCodexでミュージックビデオを演出する<a href="https://argonixy.com/ja/mvkit/">mvkit</a>もあります。<br><br>Briareusは商用ソフトウェアで、ソースコードは公開していません。Anthropic、OpenAI、xAIとは提携しておらず、承認も受けていません。Claude、Codex、Grokは各社の商標です。画面はサンプルデータです。</sub></p>
