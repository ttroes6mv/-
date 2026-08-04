---
marp: true
paginate: true
size: 16:9
header: 'GitHub × Claude Code でスライドを管理する'
---

<style>
:root {
  --ink: #1c2530;
  --muted: #5b6b7c;
  --accent: #2f6f4e;
  --accent-soft: #e8f2ec;
  --line: #d9e0e6;
  --paper: #fbfaf7;
}

section {
  background: var(--paper);
  color: var(--ink);
  font-family: "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP",
               "Yu Gothic", Meiryo, system-ui, sans-serif;
  font-size: 26px;
  line-height: 1.75;
  padding: 70px 80px 84px;
  letter-spacing: 0.01em;
  justify-content: center;
}

section::after {
  color: var(--muted);
  font-size: 16px;
}

header {
  color: var(--muted);
  font-size: 15px;
  letter-spacing: 0.06em;
  padding: 28px 80px 0;
}

h1 {
  font-size: 46px;
  color: var(--ink);
  letter-spacing: 0.005em;
  line-height: 1.35;
  margin-bottom: 0.4em;
}

h2 {
  font-size: 34px;
  color: var(--ink);
  border-bottom: 2px solid var(--accent);
  display: inline-block;
  padding-bottom: 6px;
  margin-bottom: 0.7em;
}

h3 {
  font-size: 24px;
  color: var(--accent);
  margin-bottom: 0.3em;
}

strong { color: var(--accent); font-weight: 700; }

ul, ol { margin-left: 0.2em; }
li { margin-bottom: 0.5em; }
li::marker { color: var(--accent); }

code {
  background: #eef1f3;
  color: #24404f;
  padding: 2px 7px;
  border-radius: 4px;
  font-size: 0.88em;
}

pre {
  background: #f3f5f6;
  border: 1px solid var(--line);
  border-radius: 8px;
  font-size: 20px;
  line-height: 1.6;
}

pre code { background: transparent; padding: 0; }

table {
  border-collapse: collapse;
  font-size: 23px;
  width: 100%;
}
th {
  background: var(--accent-soft);
  color: var(--ink);
  text-align: left;
  font-weight: 700;
  border-bottom: 2px solid var(--accent);
}
th, td {
  padding: 12px 16px;
  border-bottom: 1px solid var(--line);
}

blockquote {
  border-left: 4px solid var(--accent);
  background: var(--accent-soft);
  color: var(--ink);
  margin: 0;
  padding: 18px 26px;
  border-radius: 0 8px 8px 0;
  font-size: 25px;
}

.lead-sub {
  color: var(--muted);
  font-size: 24px;
  margin-top: 1.4em;
  line-height: 1.9;
}

.cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 44px;
}

.note {
  color: var(--muted);
  font-size: 21px;
  margin-top: 1.2em;
}

section.title {
  background: linear-gradient(140deg, #23423a 0%, #2f6f4e 100%);
  color: #ffffff;
  justify-content: center;
}
section.title h1 { color: #ffffff; font-size: 52px; }
section.title .lead-sub { color: #cfe3d8; }
section.title::after { color: rgba(255,255,255,0.5); }
section.title header { display: none; }

section.closing {
  background: #23423a;
  color: #ffffff;
  justify-content: center;
}
section.closing h2 {
  color: #ffffff;
  border-bottom-color: #8fc9ac;
}
section.closing strong { color: #8fc9ac; }
section.closing .lead-sub { color: #b6d2c3; }
section.closing::after { color: rgba(255,255,255,0.45); }
section.closing li::marker { color: #8fc9ac; }
section.closing header { display: none; }
</style>

<!-- _class: title -->

# スライドも、Git で管理する

<div class="lead-sub">

Markdown で書き、AI が直し、履歴が残る
2026年8月 / デモ用サンプル

</div>

---

## 結論から

> **できます。しかも、かなり快適です。**

スライドを「テキストファイル」として書けば、ソースコードと同じ仕組みがそのまま使えます。

- 変更点が**行単位で見える**
- いつでも**過去のバージョンに戻せる**
- **AI に直接編集させられる**

---

## Markdown で書くとこうなる

```markdown
---
marp: true
---

# 表紙のタイトル

---

## 2枚目の見出し

- 箇条書き
- ここに内容
```

`---` で区切るだけで、次のスライドになります。**覚えることは実質これだけ**です。

---

## 何が一番うれしいか

### 1. 差分が読める

「どこを直したか」が色付きで表示されます。パワポの `最終版_v3_修正済.pptx` から解放されます。

### 2. 巻き戻せる

3か月前の構成に戻したくなっても、コマンド一つで戻せます。

### 3. 会話で編集できる

<span class="note">「3枚目をもっと短く」「全体を10枚に圧縮して」と伝えるだけで、私が書き換えてコミットします。</span>

---

## 方式は3つ。用途で選ぶ

| 方式 | 差分の見やすさ | デザイン自由度 | 向いている用途 |
|---|---|---|---|
| **Marp**（Markdown） | ◎ | ○ | 資料・報告・社内共有 |
| **reveal.js**（HTML） | ○ | ◎ | 凝った演出・Web公開 |
| **PowerPoint**（.pptx） | ✕ | ○ | 他人にパワポで渡す時 |

<div class="note">

このスライドは **Marp** で作られています。`.pptx` も生成できますが、バイナリなので差分は見えません。

</div>

---

## ファイルの置き方

```
slides/
├── 2026-04-社内共有/
│   ├── slides.md      ← 本体。これを編集する
│   └── images/
└── marp-demo/
    └── slides.md
```

1つのフォルダに1つのスライド。画像は隣に置く。**それだけ**です。

---

## 実際の流れ

<div class="cols">

<div>

### あなた

「来週の説明会用に、10枚くらいで作って」

「4枚目、数字が古いので直して」

「PDF で書き出して」

</div>

<div>

### わたし

`slides.md` を書く → コミット

該当箇所だけ修正 → コミット

`slides.pdf` を生成

</div>

</div>

<div class="note">

やり取りはすべて履歴に残るので、「なぜこうしたか」も後から追えます。

</div>

---

## 出力は自由自在

同じ `slides.md` から、必要な形式に書き出せます。

- **HTML** — ブラウザでそのまま発表。GitHub Pages に置けば URL を共有するだけ
- **PDF** — 配布用・印刷用
- **PPTX** — どうしてもパワポが必要なとき

<div class="note">

書き出しコマンド例： `npx @marp-team/marp-cli slides.md --pdf`

</div>

---

## 注意点も正直に

- **細かいレイアウト調整は苦手**。「この図をあと3mm右へ」はパワポの方が速い
- **共同編集はできない**。Google スライドのような同時編集は不可
- **画像の多用は重くなる**。写真中心の資料には向かない

<div class="note">

文字と構成が主役の資料に強く、ビジュアル勝負の資料には向きません。

</div>

---

<!-- _class: closing -->

## まとめ

- スライドを**テキストで書けば**、Git がそのまま使える
- **差分・巻き戻し・AI編集**の3点が手に入る
- まずは **Marp（Markdown）** から始めるのがおすすめ

<div class="lead-sub">

次の一歩 — 実際に使う資料のテーマを決めて、1本作ってみる

</div>
