# PDF本棚 公開手順

PDFを本のようにならべて、スマホでもパソコンでも「つづきから」読めるWEBアプリです。
本と読書位置は **あなたのGoogleドライブ** に保存されます（無料・カード登録不要）。

所要時間：30分くらい。必要なもの：Googleアカウント、GitHubアカウント（無料）。

---

## 1. GitHub Pages でアプリを公開する

1. https://github.com にログインし、右上の「＋」→「New repository」
2. Repository name に `pdf-shelf` と入力、**Public** を選んで「Create repository」
3. 「uploading an existing file」をクリックし、このフォルダの中身をすべてドラッグ＆ドロップ
   （`index.html` `config.js` `manifest.webmanifest` `sw.js` `icons` フォルダ）→「Commit changes」
4. リポジトリの「Settings」→ 左の「Pages」→ Branch を `main`、フォルダを `/ (root)` にして「Save」
5. 1〜2分待つと、`https://あなたのユーザー名.github.io/pdf-shelf/` で開けるようになります
   （この時点では「この端末だけ」モードで動きます）

> コードは公開されますが、あなたの本や読書記録は入っていません。本はGoogleドライブにだけ保存されます。

## 2. Google Cloud で「ログイン用のID」を作る

1. https://console.cloud.google.com を開き、上部のプロジェクト選択から「新しいプロジェクト」→ 名前 `pdf-shelf` で作成
2. 左メニュー「APIとサービス」→「ライブラリ」→ **Google Drive API** を検索して「有効にする」
3. 左メニュー「Google Auth Platform」（または「OAuth 同意画面」）→「開始」
   - アプリ名：`PDF本棚`、サポートメール：自分のメール
   - 対象（Audience）：**外部**
   - 連絡先メール：自分のメール → 同意して「作成」
4. 「対象（Audience）」→「テストユーザー」→「ユーザーを追加」で **自分のGmailアドレス** を追加
5. 「クライアント」→「クライアントを作成」
   - アプリケーションの種類：**ウェブ アプリケーション**
   - 承認済みの JavaScript 生成元：`https://あなたのユーザー名.github.io`
   - 承認済みのリダイレクト URI：`https://あなたのユーザー名.github.io/pdf-shelf/`（最後の `/` を忘れずに）
   - 「作成」→ 表示された **クライアント ID**（`〜.apps.googleusercontent.com`）をコピー

## 3. config.js にIDを貼る

1. GitHubのリポジトリで `config.js` を開き、鉛筆アイコン（Edit）をクリック
2. `googleClientId: ''` の `''` の中にコピーしたIDを貼る
   例：`googleClientId: '1234567890-abc.apps.googleusercontent.com'`
3. 「Commit changes」→ 1〜2分待つ

## 4. スマホに入れる

1. スマホで `https://あなたのユーザー名.github.io/pdf-shelf/` を開き「Googleでログイン」
   - 「Googleはこのアプリを確認していません」と出たら「続行」（自分で作ったアプリなので大丈夫）
   - **Googleドライブへのアクセスにチェック** を入れて「続行」
2. ホーム画面に追加
   - iPhone：Safariの共有ボタン →「ホーム画面に追加」
   - Android：Chromeのメニュー →「アプリをインストール」（または「ホーム画面に追加」）
3. パソコンでも同じURLを開いてログインすれば、同じ本棚が出てきます

---

## 知っておくと安心なこと

- **保存場所**：Googleドライブの「PDF本棚」フォルダ。中の `library.json`（本の一覧）と `progress.json`（読んだページ・栞）は消さないでください。
- **容量**：Googleアカウントの無料容量（15GB、Gmail・写真と共有）の範囲で使えます。
- **ログインの有効期限**：1時間ごとに切れますが、アプリを開くと自動でつなぎなおします。
  テスト中のアプリは **7日ごとにGoogleの許可画面がもう一度出ます**。気になる場合は、Google Auth Platform の「対象」で「アプリを公開」にすると解消できます（drive.file だけを使うので審査は基本不要ですが、ホームページとプライバシーポリシーのURL登録を求められることがあります）。
- **オフライン**：一度開いた本は、この端末に保存され、通信がなくても読めます（最大25冊、古いものから自動で消えます）。
- **削除**：アプリで削除した本は、Googleドライブのゴミ箱に移ります（30日以内なら戻せます）。
- **ドライブに直接入れたPDF**：このアプリは安全のため「アプリで追加したファイル」しか見られません。本はアプリの「PDFを追加」から入れてください。
- **更新するとき**：ファイルを差し替えたら、`sw.js` の1行目近くの `pdfshelf-v2` を `v3` などに変えると、スマホにも新しい版が届きます。
