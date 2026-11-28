---
marp: true
theme: formal-navy
header: Formal Navy
footer: テーマサンプル
paginate: true
---

<!-- _class: title -->

# Formal Navy
## Marp テーマのサンプル
### `<!-- _class: title -->`

レイアウト・TLP・HTML要素

---

# 通常スライド — クラス指定なし

```yaml
---
marp: true
theme: formal-navy
header: Formal Navy
footer: テーマサンプル
paginate: true
---
```

- `#` に下線が付き、**強調**にはアクセント色が付きます。
- `_class` は1枚だけに適用されます。複数指定は空白区切りです。
- HTML要素の例には VS Code の `markdown.marp.enableHtml` を有効にします。

> 通常スライドの末尾に置いた引用は、下端の要点欄に表示されます。

---

<!-- _class: lead -->

# lead — 紺色の章扉
## 章タイトルとアジェンダ
### `<!-- _class: lead -->`

- **レイアウト**
- TLPラベル
- HTML要素

---

<!-- _class: section -->

# section — 淡色の章扉

`<!-- _class: section -->` で見出しと本文を上下中央に配置します。

---

<!-- _class: invert -->

# invert — 暗色配色

`<!-- _class: invert -->` で暗色に切り替えます。`title` や `lead` とも併用できます。

> 要点欄も暗色背景に合わせた配色になります。

---

<!-- _class: small -->

# small — スライド全体

`<!-- _class: small -->` で本文と箇条書きの基準サイズを27pxから23pxに縮小します。

- 見出しや表は個別のサイズ設定に従います。

---

<!-- _class: tlp-clear -->

# tlp-clear — TLP:CLEAR

`<!-- _class: tlp-clear -->`

左上にラベルを表示します。区分の用途は [FIRST TLP 2.0](https://www.first.org/tlp/) を参照してください。

---

<!-- _class: tlp-green -->

# tlp-green — TLP:GREEN

`<!-- _class: tlp-green -->`

左上にラベルを表示します。区分の用途は [FIRST TLP 2.0](https://www.first.org/tlp/) を参照してください。

---

<!-- _class: tlp-amber -->

# tlp-amber — TLP:AMBER

`<!-- _class: tlp-amber -->`

左上にラベルを表示します。区分の用途は [FIRST TLP 2.0](https://www.first.org/tlp/) を参照してください。

---

<!-- _class: tlp-red -->

# tlp-red — TLP:RED

`<!-- _class: tlp-red -->`

左上にラベルを表示します。区分の用途は [FIRST TLP 2.0](https://www.first.org/tlp/) を参照してください。

---

<!-- _class: tlp-green tlp-none -->

# tlp-none — ラベル非表示

`<!-- _class: tlp-green tlp-none -->`

色クラスを併記した場合も、左上のラベルを非表示にします。

---

<!-- _class: lead -->

# 要素単位の設定
## classの設定ではなく `<p>` を用いて一部だけ変更を行う

---

# small — 要素単位の縮小

<p class="small">この段落は19pxで表示されます。</p>

通常の文字サイズ

```html
<p class="small">この段落は19pxで表示されます。</p>

通常の文字サイズ
```

---

# tiny — 要素単位の注釈や出典

<p class="tiny">この注釈は15pxで表示されます。</p>

smallよりさらに小さい(19px -> 15px)


```html
<p class="tiny">この注釈は15pxで表示されます。</p>

smallよりさらに小さい(19px -> 15px)
```

---

# two — 要素単位の2列配置

<div class="two">
  <div>左列の内容</div>
  <div>右列の内容</div>
</div>

2列表記の下に本文を書いた場合は、1列配置として記載を続けることができます。

```html
<div class="two">
  <div>左列の内容</div>
  <div>右列の内容</div>
</div>

2列表記の下に本文を書いた場合は、1列配置として記載を続けることができます。
```

---

# panel — 要素単位の囲み

<div class="panel">背景色と余白の付いた囲みです。</div>

本文中での協調等に利用します


```html
<div class="panel">背景色と余白の付いた囲みです。</div>

本文中での協調等に利用します
```

---

# flow — 要素単位の手順の横並び

<div class="flow">
  <span>入力</span><b>→</b><span>処理</span><b>→</b><span>出力</span>
</div>

ここに本文が入ります。

```html
<div class="flow">
  <span>入力</span><b>→</b><span>処理</span><b>→</b><span>出力</span>
</div>

ここに本文が入ります。
```
