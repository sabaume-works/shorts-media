# shorts-media

sabaume のショート動画（YouTube Shorts・Instagram リール・TikTok）の**投稿用動画の置き場**です。

- 動画は `media` ブランチに置き、削除のたびにブランチを作り直して履歴に残しません。
- Buffer が投稿時にここから動画を取得します。
- 3つのSNSへの公開に成功した時点で自動削除されます（予約投稿は公開確認後の翌日）。
- 仕組み本体は非公開リポジトリ `shorts-pipeline` で管理しています。
