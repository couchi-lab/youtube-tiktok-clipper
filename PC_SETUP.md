# PC側セットアップ手順（Mac）

投稿（TikTok OAuth認可＋Direct Post）だけを自分のMacで実行する分離構成。
client key/secret とトークンはMac内にのみ置く。チャット・GitHub・
Muse環境には置かない。

## 構成

```
Muse環境: トレンド→収集→解析→選定→編集→自動判定
          → 投稿パッケージ書き出し outbox/<id>/（video.mp4 + post.json）
   ↓ 受け渡し（当面は手動: zipをダウンロードして inbox へ展開）
Mac:      inbox/<id>/ を pc_poster.py が読み、予定時刻以降に投稿
          → 成功: done/ へ移動（result.json付き） / 失敗: failed/ へ移動
```

## 1. ファイルを置く

必要なのは `pc_poster.py` と `.env.example` の2つだけ（標準ライブラリのみ、
追加インストール不要。Python 3.10以上）。

```bash
mkdir -p ~/ClipperStudio/inbox
# pc_poster.py と .env.example を ~/ClipperStudio/ に置く
cd ~/ClipperStudio
cp .env.example .env
chmod 600 .env
```

## 2. .env を書く

TikTok for Developers のアプリ画面（Credentials）を見ながら、自分で書く。

```
TIKTOK_CLIENT_KEY=（自分のclient key）
TIKTOK_CLIENT_SECRET=（自分のclient secret）
TIKTOK_REDIRECT_URI=http://127.0.0.1:3455/callback/
TIKTOK_AUDITED=false
MAX_LATE_MINUTES=180
```

アプリ側の設定が合っているかも確認する:

- Login Kit は **Desktop**、Redirect URI は上記と完全一致
- Content Posting API で **Direct Post** 有効化
- Scopes は `user.info.basic` と `video.publish`

## 3. 初回認可（1回だけ）

```bash
cd ~/ClipperStudio
python3 pc_poster.py login
```

ブラウザでTikTok認可画面が開くので、投稿先アカウントで許可する。
トークンは `.tiktok_tokens.json`（0600）に保存され、以後は自動リフレッシュ
される（access_token 2時間 / refresh_token 180日、ローテーション対応）。
状態確認は `python3 pc_poster.py status`（トークン値は表示されない）。

## 4. 投稿パッケージを受け取る

当面は手動受け渡し。Muse側が作った zip（`<id>.zip`）をダウンロードして
`inbox/` に展開する。展開後はこうなる:

```
~/ClipperStudio/inbox/<id>/video.mp4
~/ClipperStudio/inbox/<id>/post.json
```

将来の自動同期（共有フォルダ等）は未実装。

## 5. 投稿実行

```bash
cd ~/ClipperStudio
python3 pc_poster.py run --dry-run   # まず対象確認（投稿しない）
python3 pc_poster.py run             # 予定時刻を過ぎた分を投稿
```

- 予定時刻（post.json の scheduled_at、JST）前のものは `waiting` で残る
- 審査（Direct Post Audit）通過までは公開範囲 `SELF_ONLY` 固定
  （本人だけ閲覧可）。通過後に `.env` の `TIKTOK_AUDITED=true` にする
- 成功したパッケージは `done/`、失敗は `failed/` へ移動し、
  `result.json` に結果が残る。失敗分は自動リトライしない
  （二重投稿防止）。再投稿したい場合は原因を確認してから
  `failed/` から `inbox/` へ戻す。ただし `.pc_poster_state/` に
  claim が残っているものは自動再投稿されないので、TikTok側で
  投稿されていないことを確認してから claim ファイルを消す

## 6. launchd で 12:00 / 21:00 に自動実行

`~/Library/LaunchAgents/com.clipperstudio.pcposter.plist` を作る。
`/Users/<ユーザー名>` は自分のホームに置き換える。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.clipperstudio.pcposter</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/bin/python3</string>
    <string>/Users/<ユーザー名>/ClipperStudio/pc_poster.py</string>
    <string>run</string>
  </array>
  <key>WorkingDirectory</key>
  <string>/Users/<ユーザー名>/ClipperStudio</string>
  <key>StartCalendarInterval</key>
  <array>
    <dict><key>Hour</key><integer>12</integer>
          <key>Minute</key><integer>0</integer></dict>
    <dict><key>Hour</key><integer>21</integer>
          <key>Minute</key><integer>0</integer></dict>
  </array>
  <key>StandardOutPath</key>
  <string>/Users/<ユーザー名>/ClipperStudio/pc_poster.log</string>
  <key>StandardErrorPath</key>
  <string>/Users/<ユーザー名>/ClipperStudio/pc_poster.log</string>
</dict>
</plist>
```

```bash
launchctl load ~/Library/LaunchAgents/com.clipperstudio.pcposter.plist
# 止めるとき: launchctl unload ~/Library/LaunchAgents/com.clipperstudio.pcposter.plist
```

注意:

- `/usr/bin/python3` が無い/古い場合は `which python3` のパスに置き換える
- Macが寝ていた場合、launchd の StartCalendarInterval は起床後に
  遅れて実行される。そのとき予定時刻を過ぎたパッケージはそのまま投稿
  される。遅れすぎた投稿を避けたい場合は `.env` の
  `MAX_LATE_MINUTES`（例: 180）を設定すると、それ以上遅れた分は
  投稿せず `failed/` へ移る
- Macの電源が切れている間は投稿されない。次回起動後に手動で
  `python3 pc_poster.py run` するか、次回の定時実行を待つ
- ログは `pc_poster.log`。トークンやsecretはログに出ない

## トラブル時

- `TikTok未連携です` → `python3 pc_poster.py login` をやり直す
- `unknown: 前回の投稿claimが残っています` → 投稿途中で止まった可能性。
  TikTokアプリで投稿されているか確認し、されていなければ
  `.pc_poster_state/claim-<id>.json` を消して再実行する
- 認可画面でエラー → アプリ側の Redirect URI / Scopes / Direct Post
  設定を再確認する
