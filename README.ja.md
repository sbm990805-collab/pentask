<div align="center">
  <img src="frontend/public/icon-192.png" width="72" height="72" alt="">
  <h1>pentask</h1>
  <p><strong>自分のタスクとチームの予定をひと目で確認できるカレンダー</strong></p>
  <p>
    <a href="https://pentask.duckdns.org/calendar"><strong>アプリを開く</strong></a> ·
    <a href="#ローカルでの起動方法">ローカルでの起動方法</a> ·
    <a href="README.md">한국어</a>
  </p>
</div>

## 開発の目的

チームで発表の日時を決めても、資料の締め切りや準備の進み具合が別々の場所にあると、変更のたびに確認の手間がかかります。そこで、チームで共有する予定と、各自が進める作業を同じカレンダーで管理できるようにしました。

例えば、金曜日の発表はチームに共有し、木曜日までに済ませたい資料の確認は自分のタスクとして登録できます。チームの週表示では、メンバーの予定を見比べながらリハーサルの時間を探せます。

## 登録せずに試す

[公開サイト](https://pentask.duckdns.org/calendar)でログインせずにカレンダーを試せます。画面上部の言語メニューから、日本語・韓国語・英語を選べます。選んだ言語は次回も同じブラウザーで使えます。

[![日本語のログイン画面と予定のプレビュー](docs/screenshots/ja-login.png)](docs/screenshots/ja-login.png)

<table>
  <tr>
    <td width="32%"><a href="docs/screenshots/ja-calendar.png"><img src="docs/screenshots/ja-calendar.png" width="238" alt="予定を追加した後のゲスト画面"></a></td>
    <td valign="top">
      <h3>日本語で予定を追加する</h3>
      <ol>
        <li>初回はブラウザーの優先言語が日本語なら、日本語で表示されます。ほかの言語で表示された場合は、言語メニューで「日本語」を選びます。</li>
        <li>「ゲストとして体験する」を押します。スマートフォンでは先に「サンプルの予定を表示」を押します。</li>
        <li>日付を選び、「発表リハーサル」などのタイトルと開始時刻を入力して「予定を追加」を押します。</li>
        <li>予定を削除したり、「発表資料の確認」にチェックを入れたりできます。</li>
      </ol>
      <p>ゲスト体験での変更は保存されません。予定を保存したり、チームで共有したりするにはログインが必要です。</p>
    </td>
  </tr>
</table>

## 主な機能

- **予定とタスク**　月間カレンダーで予定とタスクの期限を確認できます。タスクを小さな手順に分けると、リストごとの進捗も分かります。
- **チームでの共有**　招待コードでチームに参加し、予定ごとに共有先を選べます。自分だけの予定は非公開にできます。
- **通知**　重要な予定には星印を付けられます。1日分の予定をまとめて確認したい場合は、前日または当日の好きな時刻に通知を受け取れます。

> 初めてチームに参加すると、既存の予定のうち非公開にしていないものもチームに共有されます。参加前に、予定の場所や会議のリンクを含めて公開範囲を確認してください。[共有範囲の詳細（韓国語）](https://pentask.duckdns.org/privacy.html)

## チーム開発での担当箇所

以下は、開発メンバーの `sbm990805-collab` が担当した変更の一部です。各項目から変更内容を確認できます。

| 担当箇所 | 実装・改善内容 |
| --- | --- |
| [ログイン・ゲスト体験](https://github.com/strawberrysusu/pentask/pull/135) | 日本語のブラウザーで初回から日本語を表示し、言語を切り替えても入力した予定やチェック状態が残るようにしました。 |
| [通知一覧](https://github.com/sbm990805-collab/pentask/commit/fed3b2aa042d90c8fee1815f4c83fbd031ff297d) | 未読の通知と既読の通知を分け、ベルのアイコンに未読件数を表示しました。 |
| [スマートフォン表示](https://github.com/sbm990805-collab/pentask/commit/73fe50dfd39955f7a8a760ddd8cc419d394a6e0c) | カレンダーとタスク一覧で画面上部が見切れる不具合を修正しました。 |
| [予定の通知](https://github.com/sbm990805-collab/pentask/commit/481c31711ec4ff254e997c29f7240ae04e65b76a) | 重要な予定に星印を付ける機能と、1日分の予定をまとめて通知する時刻を設定する機能を実装しました。 |
| [チームカレンダー](https://github.com/sbm990805-collab/pentask/commit/01242f8ed2b16300bf8c0937af2f042e0a2049bb) | メンバー変更後に予定の再取得に失敗すると、チームを離れた人の予定や集計結果が画面に残る不具合を修正し、[再発防止のテスト](frontend/tests/teamCalendarReload.test.ts)を追加しました。 |
| [固定メモ](https://github.com/sbm990805-collab/pentask/commit/1249fcaad32dfde926ba929bd291774831b9f9d1) | 個人用とチーム共有用のメモを分け、複数人が同時に編集したときにほかの人の変更を上書きしないようにしました。 |

## ローカルでの起動方法

フロントエンドには React・TypeScript・Vite・Tailwind CSS、バックエンドには Spring Boot・Spring Data JPA、データベースには MySQL を使用しています。

Git、JDK 17、Node.js 24、MySQL 8 を用意します。日本語対応を含む最新版は、[チームのリポジトリ](https://github.com/strawberrysusu/pentask)から取得してください。

```sh
git clone https://github.com/strawberrysusu/pentask.git
cd pentask
```

1. ローカルの MySQL に管理者として接続します。[初期設定用 SQL](docs/db/01_create_database.sql) の `your-password` を開発用のパスワードに置き換えて一度だけ実行し、データベース `smart_planner` とユーザー `planner` を作成します。変更した SQL は保存しないでください。
2. [設定ファイルの例](config/secret.properties.example)を `config/secret.properties` にコピーし、`spring.datasource.password` に同じパスワードを設定します。
3. プロジェクトのルートでターミナルを2つ開き、以下のコマンドをそれぞれ実行します。

**バックエンド**（Windows では `.\gradlew.bat bootRun`）

```sh
./gradlew bootRun
```

**フロントエンド**

```sh
cd frontend
npm ci
npm run dev
```

両方が起動したら、[http://localhost:5173/calendar](http://localhost:5173/calendar) を開きます。Vite が `/api` へのリクエストをポート 8080 のバックエンドに転送します。

テストはプロジェクトのルートで `./gradlew test`、`frontend` で `npm test` を実行します。フロントエンドのビルドは `npm run build`、静的解析は `npm run lint` です。
