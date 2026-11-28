# Marp Theme: Formal Navy

紺色を基調とした、講演や勉強会向けの Marp for VS Code 用カスタムテーマです。表紙、章扉、通常スライド、暗色配色に対応し、左上にTLPラベルを表示できます。

## 基本設定

### Marp for VS Code にテーマを登録する

VS Codeの設定で **Markdown > Marp: Themes** を開き、以下のURLを追加します。既存の Formal のURLも同じ設定に登録できます。

```text
https://raw.githubusercontent.com/hogehuga/vulnRespStudyGroup/refs/heads/master/marp-themes/formal-navy/formal-navy.css
```

`settings.json` で指定する場合は、`markdown.marp.themes` の配列にURLを追加します。

```json
{
  "markdown.marp.themes": [
    "https://raw.githubusercontent.com/hogehuga/vulnRespStudyGroup/refs/heads/master/marp-themes/formal/formal.css",
    "https://raw.githubusercontent.com/hogehuga/vulnRespStudyGroup/refs/heads/master/marp-themes/formal-navy/formal-navy.css"
  ]
}
```

### Markdownでテーマを指定する

MarpのMarkdownファイルの先頭で `theme: formal-navy` を指定します。`header`、`footer`、`paginate` は必要に応じて追加します。

```markdown
---
marp: true
theme: formal-navy
header: 資料名・イベント名
footer: 補足情報や出典
paginate: true
---
```

ヘッダーは右上、フッターは左下、ページ番号は右下に表示されます。

設定とクラスの記述例は [sample.md](./sample.md)、出力例は [sample.pdf](./sample.pdf) を参照してください。

## 機能と使い方

### 1. TLP（Traffic Light Protocol）の切り替え

スライドの左上に、黒背景と区分に応じた文字色でTLPラベルを表示します。ラベルの文字と配色はテーマのCSSで描画します。

| クラス | 左上の表示 | 文字色 |
| --- | --- | --- |
| `tlp-red` | TLP:RED | `#FF2B2B` |
| `tlp-amber` | TLP:AMBER | `#FFC000` |
| `tlp-green` | TLP:GREEN | `#33FF00` |
| `tlp-clear` | TLP:CLEAR | `#FFFFFF` |
| `tlp-none` | 非表示 | — |

配布範囲の定義は [FIRST TLP 2.0](https://www.first.org/tlp/) を参照してください。

`<!-- class: tlp-green -->` は、そのスライドと後続のスライドに適用されます。`<!-- _class: tlp-red -->` は、そのスライドだけに適用されます。複数のクラスを指定する場合は、空白で区切ります。

```markdown
<!-- class: tlp-green -->

# TLP:GREEN のスライド

---

<!-- _class: lead tlp-green -->

# 紺色の章扉

---

<!-- _class: tlp-none -->

# このスライドだけラベルを非表示
```

色クラスを指定しない場合、ラベルは表示されません。`tlp-none` を色クラスと併記した場合も非表示になります。

### 2. スライドの種類（レイアウト）

| クラス | 用途 |
| --- | --- |
| `title` | 紺色の表紙 |
| `lead` | 紺色の章扉。アジェンダを右下に表示 |
| `section` | 淡色の章扉。見出しと本文を上下中央に配置 |
| 指定なし | 明るい背景の通常スライド |
| `invert` | 暗色配色。`title` や `lead` と併用可能 |
| `small` | スライド全体の本文の基準サイズを27pxから23pxに縮小 |

#### a. `title` — 表紙

`#` にタイトル、`##` に副題、`###` に補足を書きます。`###` は右寄せに、続く段落は発表者情報などを置く右下の領域に表示します。

```markdown
<!-- _class: title -->

# 資料タイトル
## 副題
### タイトルの補足

発表者名  
所属
```

#### b. `lead` — 紺色の章扉

`#` の下線を上下中央付近に配置します。`##` に章の概要、`###` に所要時間などを書けます。箇条書きは右下に表示され、現在の章を `**強調**` で示せます。

```markdown
<!-- _class: lead -->

# レイアウトの種類
## 章扉と通常スライド
### 約5分

- **レイアウト**
- TLPラベル
- HTML要素
```

#### c. `section` — 淡色の章扉

見出しと短い本文を、淡色の背景上で上下中央に配置します。

```markdown
<!-- _class: section -->

# HTML要素の使い方

文字サイズや列配置を、スライドの一部に適用します。
```

#### d. 通常スライド

先頭の `#` に下線が付きます。本文では、見出し、箇条書き、表、コード、引用などを使えます。スライド末尾のトップレベルの引用は下端の要点欄に配置されます。要点欄は2行までを目安にしてください。

```markdown
# 通常スライド

## 本文の見出し

- 箇条書きの例
- **強調**の例

> ここにスライドの要点を書きます。
```

#### e. `invert` — 暗色配色

`<!-- _class: invert -->` で通常スライドを暗色にします。`<!-- _class: lead invert -->` のようにレイアウトクラスと組み合わせると、そのレイアウトで暗色配色を使えます。

#### f. `small` — スライド全体の本文を縮小

`<!-- _class: small -->` で本文や箇条書きの基準サイズを縮小します。見出しや表などは、それぞれのサイズ設定に従います。

### 3. スライド内のHTML要素に指定するクラス

以下のクラスは、対象のHTML要素の `class` 属性で指定します。Marp for VS Codeでは、信頼済みのワークスペースで `markdown.marp.html` を確認してください。

| クラス | 用途 | 記述例 |
| --- | --- | --- |
| `small` | 要素の文字を19pxに縮小 | `<p class="small">本文</p>` |
| `tiny` | 注釈や出典を15pxで表示 | `<p class="tiny">出典</p>` |
| `two` | 直下の要素を等幅の2列に配置 | `<div class="two">…</div>` |
| `panel` | 背景色と余白の付いた囲み | `<div class="panel">補足</div>` |
| `flow` | 手順を横並びに配置 | `<div class="flow">…</div>` |

`two` は左右の列をまとめる親要素に指定します。`panel` と組み合わせると、各列を囲みとして表示できます。

```html
<div class="two">
  <div class="panel">左列の内容</div>
  <div class="panel">右列の内容</div>
</div>
```

`flow` は各手順を `span`、手順間の矢印を `b` で記述します。

```html
<div class="flow">
  <span>入力</span><b>→</b><span>処理</span><b>→</b><span>出力</span>
</div>
```

## 参考

- [Formal テーマ](../formal/)
- [Marp for VS Code](https://github.com/marp-team/marp-vscode)
- [FIRST TLP 2.0](https://www.first.org/tlp/)