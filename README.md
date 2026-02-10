# QuizGen - 論文・書籍クイズ生成PWA

AIが論文や書籍の内容から自動的にクイズを生成するプログレッシブWebアプリケーション（PWA）です。

## 主な機能

- 📄 **PDF直接アップロード**: PDFファイルから直接テキストを抽出してクイズ生成
- 🔍 **文献情報入力**: タイトルと著者を入力してウェブ検索ベースでクイズ生成
- 📝 **多様な問題形式**: 選択式（4択）と記述式の混合問題
- 🎯 **適切な問題数**: 
  - 論文：全体で20問
  - 書籍：章ごとに3問
- ⚡ **難易度設定**: 
  - 必須（これだけは覚えておきたい）
  - オプション（余裕があれば覚えておきたい）
- 📱 **PWA対応**: スマホやタブレットにインストール可能
- 🎨 **洗練されたUI**: 学習に集中できるモダンなデザイン

## セットアップ方法

### 1. ファイル構成

```
quiz-gen/
├── quiz-generator.html  # メインアプリケーション
├── manifest.json        # PWAマニフェスト
├── sw.js               # サービスワーカー
├── icon-192.png        # アイコン (192x192)
├── icon-512.png        # アイコン (512x512)
└── README.md
```

### 2. アイコンの準備

以下のサイズのアイコンを作成してください：
- `icon-192.png` (192x192px)
- `icon-512.png` (512x512px)

オンラインツール（[Favicon Generator](https://favicon.io/)など）で簡単に作成できます。

### 3. GitHub Pagesへのデプロイ

#### 方法1: GitHubウェブインターフェース

1. GitHubで新しいリポジトリを作成
2. すべてのファイルをアップロード
3. Settings → Pages → Source で `main` ブランチを選択
4. 公開URLが表示されます（例: `https://username.github.io/quiz-gen/`）

#### 方法2: Git コマンドライン

```bash
# リポジトリをクローン
git clone https://github.com/yourusername/quiz-gen.git
cd quiz-gen

# ファイルを追加
git add .
git commit -m "Initial commit"
git push origin main

# GitHub Pagesを有効化（設定画面で）
```

### 4. Claude APIキーの設定

**重要**: このアプリはClaude APIを使用します。セキュリティのため、APIキーを直接コードに埋め込まないでください。

#### 推奨される実装方法：

1. **ユーザーに入力してもらう方式**（最も簡単）:
   - アプリ起動時にAPIキーを入力してもらう
   - ローカルストレージに保存（注意：完全には安全ではない）

2. **バックエンドサーバー経由**（推奨）:
   - Cloudflare Workers、Vercel、Netlify Functionsなどでプロキシを作成
   - APIキーはサーバー側で管理

3. **環境変数とビルドプロセス**:
   - GitHub Actionsなどで環境変数を設定
   - ビルド時にAPIキーを注入

### 5. 使い方

1. デプロイされたURLにアクセス
2. PDFファイルをアップロード、または文献情報を入力
3. 論文か書籍かを選択
4. 「クイズを生成」ボタンをクリック
5. 生成されたクイズに回答
6. 「採点する」で結果を確認

## ローカルでのテスト

```bash
# シンプルなHTTPサーバーを起動
python -m http.server 8000

# または Node.js の場合
npx serve
```

ブラウザで `http://localhost:8000` にアクセスしてテストできます。

## PWAとしてインストール

1. 対応ブラウザ（Chrome、Edge、Safariなど）でアプリを開く
2. アドレスバーの「インストール」アイコンをクリック
3. または、ブラウザメニューから「ホーム画面に追加」を選択

## カスタマイズ

### デザインの変更

`quiz-generator.html`のCSS変数を編集：

```css
:root {
    --bg-primary: #0f0f1e;
    --accent-primary: #00d9ff;
    /* その他の色をカスタマイズ */
}
```

### 問題数の調整

JavaScriptのプロンプト部分を編集：

```javascript
// 論文の問題数を変更
prompt = `20問のクイズを生成してください。`
// → `30問のクイズを生成してください。`

// 書籍の章ごとの問題数を変更
prompt = `各章ごとに3問ずつ`
// → `各章ごとに5問ずつ`
```

## 技術スタック

- **フロントエンド**: HTML5, CSS3, Vanilla JavaScript
- **PDFパーサー**: PDF.js
- **AI**: Anthropic Claude API
- **PWA**: Service Worker, Web App Manifest

## トラブルシューティング

### PDFが読み込めない
- ファイルサイズが大きすぎる可能性があります（20MB以下推奨）
- スキャンされたPDFの場合、OCRが必要な場合があります

### クイズが生成されない
- APIキーが正しく設定されているか確認
- ネットワーク接続を確認
- ブラウザのコンソールでエラーを確認

### PWAがインストールできない
- HTTPSでホストされているか確認（GitHub Pagesは自動的にHTTPS）
- manifest.jsonとsw.jsが正しく配置されているか確認
- アイコンファイルが存在するか確認

## ライセンス

MIT License

## 貢献

プルリクエストを歓迎します！バグ報告や機能要望はIssueで受け付けています。
