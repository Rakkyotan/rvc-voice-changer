# RVC軽量高速ボイスチェンジャー

Windows版の[配布ページ](https://rakkyotan.github.io/rvc-voice-changer/)です。最新版は **v1.0.5 低遅延試験β** です。

- [Windows版 v1.0.5 低遅延試験β](./RVC-Lite-Windows-v1.0.5-LowLatency-beta1.zip)
- [Windows版 v1.0.4 無料β](./RVC-Lite-Windows-v1.0.4-beta.zip)

試験モードを使うには、設定の「再生バッファ」で「低遅延試験（余裕40 ms）」を選びます。処理が遅れた場合も再生時刻を固定し、間に合った部分を再生します。詳しくはZIP同梱の「1.0.5低遅延試験.md」を参照してください。

## GitHub Pagesで配信する

このフォルダーの中身を専用リポジトリ `rvc-voice-changer` の `main` に入れます。リポジトリの **Settings → Pages** で **Deploy from a branch → main → / (root)** を選びます。すべてのページ内リンクとダウンロードはリポジトリ名が変わっても動作します。

配布ページの計測値は、2026年11月23日のWindows版v1.0.3試用時の録画に基づく変換処理時間です。v1.0.5試験βの実機での遅延と音声欠落は未計測です。
