# お年玉競り（マルチ対応Webアプリ）

友達向けお年玉イベント用の競りアプリ。景品10種を1から順に（安い→高価）競りにかけ、
参加者は持ちポイントで入札する。ポイントは持ち越し＋ラウンド進行ごとに全員へ一定額が加算されるので、
後半の大物のために温存する駆け引きができる。

- 公開: GitHub Pages（静的ホスティング）
- 同期: Firebase Realtime Database（全員の画面がリアルタイム更新）
- 構成: `index.html` 1ファイルのみ（ビルド不要）
- Firebase未設定でも「ローカルデモモード」で動く（同じブラウザのタブ間だけ同期。動作確認用）

## 遊び方

1. GMが `index.html?gm=1` を開き、景品・初期ポイント・ラウンド加算ポイントを設定して保存。
2. 参加者に通常URL（`?gm=1` なし）を共有。参加者は名前を入れて参加。
3. GMが「競り開始」。全員に初期ポイントが付与され、第1景品の競りが始まる。
4. 参加者は残ポイントの範囲で、現在最高額より高い額を入札。
5. GMが「落札確定 → 次の景品へ」。落札者のポイントが引かれ、全員に加算ポイントが付き、次の景品へ。
   入札が無ければ流札。10番目を確定すると終了し、落札履歴が残る。
6. 途中参加でも初期ポイント＋これまでの加算分がまとめて付く。
7. GMは参加者表の名前クリックでポイント手動調整、「リセット」で準備中に戻せる。

部屋を分けたいときは `?room=部屋名`（GMは `?gm=1&room=部屋名`）。
※ GMモードはURLパラメータだけの簡易切り替えで、認証ではない。GM用URLは参加者に渡さないこと。

## セットアップ手順

### 1. Firebaseプロジェクト作成

1. [Firebaseコンソール](https://console.firebase.google.com/) で「プロジェクトを追加」。
   名前は任意（例: `otoshidama-auction`）。Googleアナリティクスは無効でOK。
2. 左メニュー「構築」→「Realtime Database」→「データベースを作成」。
   ロケーションは任意（例: `asia-southeast1`）。セキュリティルールは「ロックモード」で開始。
3. 「ルール」タブで以下に書き換えて公開する（イベント用にこの部屋だけ読み書き許可）:

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

   ※ 誰でも読み書きできる設定。イベントが終わったらルールを
   `{ "rules": { ".read": false, ".write": false } }` に戻すか、プロジェクトを削除すること。
4. プロジェクト設定（歯車アイコン）→「マイアプリ」→ Web（`</>`）を追加し、
   表示される `firebaseConfig` をコピーする。`databaseURL` が含まれていることを確認
   （含まれていない場合は Realtime Database 画面上部のURLを手で足す）。

### 2. configを埋め込む

`index.html` 冒頭の `FIREBASE_CONFIG` のプレースホルダを、コピーした値に書き換える。

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza....",
  authDomain: "otoshidama-auction.firebaseapp.com",
  databaseURL: "https://otoshidama-auction-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "otoshidama-auction",
  storageBucket: "otoshidama-auction.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef"
};
```

参加者全員のブラウザで同期するには、この埋め込みが必須
（GM画面の設定貼り付けは、そのブラウザだけのテスト用）。
apiKey等は公開前提の識別子で、秘密情報ではない（アクセス制御は上記ルール側）。

### 3. GitHub Pagesで公開

1. GitHubにリポジトリを作成（例: `otoshidama-auction`、Public）。
2. `index.html`（とこの `README.md`）を push する。

```bash
git init
git add index.html README.md
git commit -m "お年玉競り"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/otoshidama-auction.git
git push -u origin main
```

3. リポジトリの Settings → Pages → Branch を `main` / `(root)` にして保存。
4. 数分後 `https://<ユーザー名>.github.io/otoshidama-auction/` で公開される。
   - 参加者用: そのURLそのまま
   - GM用: そのURL + `?gm=1`

## ローカルで試す（デモモード）

`index.html` をブラウザで開くだけで動く（Firebase未設定時は自動でデモモード）。
GM用タブ（`?gm=1`）と参加者タブを複数開くと、タブ間で同期するので流れを確認できる。
GM画面下部の「Firebase設定」に config を貼れば、そのブラウザだけ同期モードのテストも可能。

## 仕様メモ

- 入札・落札確定・参加は Realtime Database のトランザクションで処理するので、
  同時入札でも最高額の競合で壊れにくい。
- データは `rooms/<部屋名>` に1つの状態オブジェクトとして保存される。
- 参加者IDはブラウザの localStorage に保存。同じブラウザで開き直しても同じ参加者として扱われる。
  別の人として入り直したい場合は localStorage の `otoshidama_player_<部屋名>` を消す。
