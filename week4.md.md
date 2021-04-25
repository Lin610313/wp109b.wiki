# 第四周筆記

## CSS Combinator
### Descendant Selector
```
<div>
  <p>Paragraph 1 in the div.</p>
  <p>Paragraph 2 in the div.</p>
  <section><p>Paragraph 3 in the div.</p></section>
</div>

```
### Child Selector (>)//定位孩子
```
<div>
  <p>Paragraph 1 in the div.</p>
  <p>Paragraph 2 in the div.</p>
  <section><p>Paragraph 3 in the div.</p></section> <!-- not Child but Descendant -->
  <p>Paragraph 4 in the div.</p>
</div>
```
### Adjacent Sibling Selector (+)//定位兄弟，立即兄弟，在後面的算，前面的不算
```
<p>The + selector is used to select an element that is directly after another specific element.</p>
<p>The following example selects the first p element that are placed immediately after div elements:</p>

<div>
  <p>Paragraph 1 in the div.</p>
  <p>Paragraph 2 in the div.</p>
</div>

<p>Paragraph 3. After a div.</p>
<p>Paragraph 4. After a div.</p>

<div>
  <p>Paragraph 5 in the div.</p>
  <p>Paragraph 6 in the div.</p>
</div>

<p>Paragraph 7. After a div.</p>
<p>Paragraph 8. After a div.</p>
```
### General Sibling Selector (~)
```
div ~ p {
  background-color: yellow;
}
</style>
</head>
<body>

<h2>General Sibling Selector</h2>
<p>The general sibling selector (~) selects all elements that are siblings of a specified element.</p>

<p>Paragraph 1.</p>

<div>
  <p>Paragraph 2.</p>
</div>

<p>Paragraph 3.</p>
<code>Some code.</code>
<p>Paragraph 4.</p>

```
## CSS Overflow
### visible
```
You can use the overflow property when you want to have better control of the layout. The overflow property specifies what happens if content overflows an element's box.
會超出框外
```
```
div {
  width: 200px;
  height: 50px;
  background-color: #eee;
  overflow: visible;
}
```
### hidden
```
With the hidden value, the overflow is clipped, and the rest of the content is hidden:
會遮住框外的地方
```
```
div {
  overflow: hidden;
}
```
### scroll
```
Setting the value to scroll, the overflow is clipped and a scrollbar is added to scroll inside the box. Note that this will add a scrollbar both horizontally and vertically (even if you do not need it):
做出拉條，可上下移動，就算不需要
```
```
div {
  overflow: scroll;
}

```
### auto
```
The auto value is similar to scroll, but it adds scrollbars only when necessary:
類似scroll但只有需要才用
```
```
div {
  overflow: auto;
}
```
### overflow-x and overflow-y
```
The overflow-x and overflow-y properties specifies whether to change the overflow of content just horizontally or vertically (or both):

overflow-x specifies what to do with the left/right edges of the content.
overflow-y specifies what to do with the top/bottom edges of the content.
指定X或Y
```
```
div {
  overflow-x: hidden; /* Hide horizontal scrollbar */
  overflow-y: scroll; /* Add vertical scrollbar */
}
```
