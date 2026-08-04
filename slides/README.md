# slides

Markdown で書いたプレゼンスライドを置く場所。

1フォルダ = 1スライド。本体は `slides.md` で、これを編集すれば内容が変わります。

```
slides/
└── marp-demo/
    ├── slides.md     ← 編集するのはこれだけ
    ├── index.html    ← ブラウザで開いて発表する用（自動生成）
    └── slides.pdf    ← 配布・印刷用（自動生成）
```

## 書き方

`---` で区切ると次のスライドになります。

```markdown
---
marp: true
---

# 表紙のタイトル

---

## 2枚目の見出し

- 箇条書き
```

## 書き出し方

[Marp CLI](https://github.com/marp-team/marp-cli) を使います。Node.js があれば
インストール不要で、そのまま実行できます。

```bash
cd slides/marp-demo

# ブラウザで発表する用の HTML
npx @marp-team/marp-cli slides.md -o index.html --html

# 配布用の PDF
npx @marp-team/marp-cli slides.md -o slides.pdf --pdf

# PowerPoint が必要なとき
npx @marp-team/marp-cli slides.md -o slides.pptx --pptx

# 書きながらブラウザで確認（保存するたび自動更新）
npx @marp-team/marp-cli slides.md --watch --preview
```

VS Code を使う場合は拡張機能「Marp for VS Code」を入れると、
編集画面の横にプレビューが出ます。

## 注意

PDF や PPTX への書き出しには Chrome / Chromium が必要です。
日本語が豆腐（□）になる場合は、日本語フォントが入っていない環境です。
