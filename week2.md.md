## ### # 第二週筆記

## 超連結

```html
<!DOCTYPE html>
<html>
<body style="background-color:powderblue;">

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>

```
## HTML Formatting Elements

*[格式元素](Formatting1.md)
```md
● <b> - Bold text  ※粗體文字
● <strong> - Important text   ※重要文字
● <i> - Italic text   ※斜體文字
● <em> - Emphasized text   ※強調文字
● <mark> - Marked text   ※標記文字
● <small> - Smaller text   ※較小文字
● <del> - Deleted text   ※刪除文字
● <ins> - Inserted text     ※插入文字
● <sub> - Subscript text    ※下標文字
● <sup> - Superscript text     ※上標文字
```

## HTML Quotation and Citation Elements

*[引用](Quotation1.md)
```md
<blockquote>  ※整段格言、標註(可引用來源、連結，整段縮排表現)  //元素定義了從另一個來源引用的部分
<q>   ※格言  //標記定義了短引號
<abbr>  ※縮寫  //標籤定義了縮寫或首字母縮寫
<address>   ※聯繫信息、地址(表現方式：斜體)  //標記定義了文檔或文章的作者/所有者的聯繫信息
<cite>   ※工作標題、引用  //標籤定義了創意作品的標題
<bdo>   ※雙向覆蓋(文字反向)  //標籤用於覆蓋當前文本方向
```


## HTML Comment

*[註解](comment.md)
```md
<!-- Write your comments here -->
```

## HTML Color

*[顏色](color.md)

```md
<h1 style="background-color:Tomato;">Tomato</h1>
<h1 style="border: 2px solid Tomato;">Hello World</h1>
```

### 超連結 color
```
<!DOCTYPE html>
<html>
<body>

<p>Same as color name "Tomato":</p>

<h1 style="background-color:rgb(255, 99, 71);">rgb(255, 99, 71)</h1>
<h1 style="background-color:#ff6347;">#ff6347</h1>
<h1 style="background-color:hsl(9, 100%, 64%);">hsl(9, 100%, 64%)</h1>

<p>Same as color name "Tomato", but 50% transparent:</p>
<h1 style="background-color:rgba(255, 99, 71, 0.5);">rgba(255, 99, 71, 0.5)</h1>
<h1 style="background-color:hsla(9, 100%, 64%, 0.5);">hsla(9, 100%, 64%, 0.5)</h1>

<p>In addition to the predefined color names, colors can be specified using RGB, HEX, HSL, or even transparent colors using RGBA or HSLA color values.</p>

</body>
</html>
```


# CSS

```
    Cascading Style Sheets (CSS) is used to format the layout of a webpage.
CSS can be added to HTML documents in 3 ways:

Inline - by using the style attribute inside HTML elements
Internal - by using a <style> element in the <head> section
External - by using a <link> element to link to an external CSS file
```
```
  *框框 border
  *框內留白 padding
  *框外留白 margin
```
## 超連結
```
<!DOCTYPE html>
<html>
<head>
<style>
body {background-color: lightblue;}
h1   {
	color: white;
	text-align:right;
}
p    {
	font-family:verdana ;
    font-size:20px;
    }
</style>
</head>
<body>

<h1>My First CSS Example.</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

## Javascript

```
<!DOCTYPE html>
<html>
<body>

<h1>My First JavaScript</h1>

<p id="demo">JavaScript can change the style of an HTML element.</p>

<script>
function myFunction() {
  document.getElementById("demo").style.fontSize = "25px"; 
  document.getElementById("demo").style.color = "orange";
  document.getElementById("demo").style.backgroundColor = "yellow";        
}
</script>

<button type="button" onclick="myFunction()">Click Me!</button>

</body>
</html>
```

## Html id
*[CSS的定位](id.md)
```md
<!DOCTYPE html>
<html>
<head>
<style>
#p01 {
  
  color: blue;
  
} 
</style>
</head>
<body>


<p>This is garagraph</p>
<p>This is garagraph</p>
<p id="p01">Hello world</p>

</body>
</html>
```
## w3school
```
<!DOCTYPE html>
<html>
<body>

<h2>網頁設計</h2>
<p><a href=https://www.w3schools.com/html>w3schools HTML簡介</a></p>

</body>
</html>
```