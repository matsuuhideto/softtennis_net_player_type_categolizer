相手前衛タイプ診断・ペア対策（PWA）

■ 公開のしかた
このフォルダの中身をそのまま HTTPS のWebサーバーに置きます（後衛診断アプリと同じ手順）。
例：GitHub Pages、Netlify（フォルダをドラッグ＆ドロップ）、Cloudflare Pages など。
※ PWA（ホーム画面に追加・オフライン動作）は HTTPS でのみ有効です。

■ スマホへのインストール
iPhone：Safariで開く → 共有 → 「ホーム画面に追加」
Android：Chromeで開く → メニュー → 「アプリをインストール」

■ ファイル構成
index.html            アプリ本体
manifest.webmanifest  PWA設定
sw.js                 オフライン用キャッシュ
icon-*.png / apple-touch-icon.png  アイコン

■ 更新するとき
index.html を直したら、sw.js の CACHE='zenei-shindan-v1' の数字を上げてください（v2など）。
端末側のキャッシュが新しい版に入れ替わります。

■ データ
診断・試合メモは各端末のブラウザ内（localStorage）だけに保存されます。
後衛診断アプリとは保存キーが別なので、同じサーバーに置いても干渉しません。
