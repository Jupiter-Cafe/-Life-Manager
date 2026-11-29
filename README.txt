Life Manager 2.0
静的版: HTTPSで index.html, extras.js, sw.js, manifest.json, icons を公開。旧版と同一オリジンなら既存 localStorage を引き継ぐ。別オリジンならJSONバックアップで移行。
サーバー版: Node.js 20以上、npm install、SHARE_KEY（24文字以上のランダムな秘密）を環境変数に設定し npm start。HTTPSリバースプロキシと永続ディスクを使用。DATA_FILEで保存先指定。VAPID_SUBJECTは管理者の連絡先。共有キーを家族だけに渡す。単一家族用、手動全置換同期（競合自動解決なし）。通知登録時と記録変更後はクラウド送信が必要。通知は日本時間の当日・前日、サーバー稼働時。iOSはホーム画面追加が必要。秘密ファイルは公開しない。
AI: OPENAI_API_KEY と OPENAI_MODEL をサーバーに設定。API利用料金は別。未設定時は簡易提案。
Amazon: PRICE_PROVIDER_URL と PRICE_PROVIDER_KEY を設定。これは別途契約・実装する正規価格データ提供サービスのHTTPSエンドポイント。GET ?asin=... に対し {currency:"JPY",condition:"new",inStock:true,total:送料税込合計の数値} を返す契約。Amazon APIへの直接接続は未実装。ASIN単位、約1時間ごと。未設定時は監視不可。
バーコード: 対応ブラウザのBarcodeDetector、商品名はOpen Food Facts。非対応時は番号手入力。OCR: Tesseract.jsをCDNから取得、日本語・英語、結果を確認して登録。ネット接続必要。
構文チェックのみ実施。実機、外部API、プッシュ配信、サーバー公開は未検証。

V3追加: Googleカレンダーへの個別予定登録リンク（OAuth・双方向同期なし）。ゴミ収集日を初回日付と繰り返し日数で手動登録。祝日例外は手動調整。レシート画像は家計簿画面からIndexedDBに保存・個別出力。通常のバックアップや同期には画像を含めない。ホーム内ウィジェット4種類は設定から表示切替可能。OSネイティブウィジェットではない。
