# exhibition-tracker-feed

企画展アプリの通知を Claude Duet に届けるための公開フィード。
非公開リポジトリ Sukkaris/exhibition-tracker の GitHub Actions が毎日自動で書き換える。手で編集しない。

- `notifications.json` — LINE に送った通知と同じ文面(直近30日分)
- `status.json` — 展覧会データの最終取得時刻(`fetchedAt`)と通知処理の最終実行日(`lastRun`)

展覧会の一覧そのものは置いていない。
