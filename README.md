# 英語脳 Training Log

5月6日スタートの6ヶ月英語学習トラッカーです。

## Vercel へのデプロイ手順

### 方法A：Vercel CLI（推奨）

```bash
# 1. Vercel CLI をインストール（未インストールの場合）
npm install -g vercel

# 2. このフォルダに移動
cd english-brain-tracker

# 3. デプロイ
vercel

# 初回はブラウザでログイン画面が開きます。
# 質問はすべてデフォルト（Enter）で OK。
# 完了すると https://xxxx.vercel.app のURLが発行されます。
```

### 方法B：ドラッグ＆ドロップ

1. https://vercel.com にログイン（GitHubアカウント推奨）
2. ダッシュボードの「Add New → Project」
3. 「Import Git Repository」ではなく下部の「Deploy from your computer」
4. `english-brain-tracker` フォルダをドラッグ＆ドロップ
5. 自動デプロイ完了

## データについて

- すべてのチェックデータは **ブラウザのlocalStorage** に保存されます
- 同じデバイス・同じブラウザで使い続ける限り、データは保持されます
- iPhoneのSafariでホーム画面に追加すると、アプリのように使えます

## ホーム画面への追加（iPhone）

1. Safariでサイトを開く
2. 下部の共有ボタン（□↑）をタップ
3. 「ホーム画面に追加」→「追加」
