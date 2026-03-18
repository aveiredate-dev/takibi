# おやすみ焚き火 🔥

焚き火を眺めながら眠りにつくPWAアプリ。
1分タップしないと寝落ち判定 → 翌朝「◯分で寝落ちしました」通知。

## ファイル構成

```
takibi-pwa/
├── index.html      # アプリ本体
├── manifest.json   # PWA設定
├── sw.js           # Service Worker（オフライン対応・通知）
├── vercel.json     # Vercelデプロイ設定
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## Vercelへのデプロイ手順（無料・5分）

1. https://vercel.com でアカウント作成
2. 「Add New Project」→「Upload」でこのフォルダをまるごとアップ
3. デプロイ完了 → URLが発行される

## iPhoneでホーム画面に追加

1. Safariでデプロイ先URLを開く
2. 共有ボタン →「ホーム画面に追加」
3. アイコンが追加されてネイティブアプリっぽく動く

## Androidでインストール

1. Chromeでデプロイ先URLを開く
2. 「アプリをインストール」バナーが出る or メニュー→「ホーム画面に追加」

## 通知について

- ローカル通知：翌朝8時に寝落ち結果を通知（SW経由）
- サーバー通知：別途Vercel Functionsを追加すれば可能

## 今後の拡張案

- [ ] 週間グラフ（平均寝落ち時間の可視化）
- [ ] 薪の種類追加
- [ ] Vercel Functions でサーバーサイド通知
- [ ] Capacitorでネイティブアプリ化 → App Store申請
