# おはぎ（Ohagi） — Portfolio

デザインと実装を横断して、使う人の体験を整えるポートフォリオサイトです。外部ビルドに依存しない静的構成なので、GitHub Pagesでそのまま公開できます。

## 編集する場所

- `index.html`: 名前、プロフィール、制作実績、SNSリンク、メールアドレス
- `styles.css`: 配色、タイポグラフィ、レイアウト
- `script.js`: モバイルメニュー、スクロール表示、年号

制作実績のリンクは、`index.html` の `work-link` 要素にある `href="#contact"` を各実績のURLへ差し替えてください。リンク先が未定の間は、お問い合わせセクションへ案内する状態にしています。

## ローカルで確認

```bash
python3 -m http.server 3000
```

ブラウザで `http://localhost:3000` を開いてください。

## GitHub Pages

GitHubリポジトリの Settings → Pages から、Deploy from a branch / `main` / `/ (root)` を選択すると公開できます。独自ドメインを利用する場合はGitHub側で設定してください。
