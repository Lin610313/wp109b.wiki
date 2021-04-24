# 第三週筆記

## CSS

```
● CSS stands for Cascading Style Sheets  //階層式的樣式表
● CSS describes how HTML elements are to be displayed on screen, paper, or in other media
● CSS saves a lot of work. It can control the layout of multiple web pages all at once
● External stylesheets are stored in CSS files


[CSS 連結](https://www.w3schools.com/css/css_intro.asp)
```
## 
CSS Syntax
```
●  selector            declaration                          
●    ↓            ↓ ↓ ↓ ↓  ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓                
●    h1       {c o l o r: blue ; font-size : 12px;}         
●                ↑          ↑       ↑          ↑           
●              property   value  property    value         
```
```
The selector points to the HTML element you want to style.

The declaration block contains one or more declarations separated by semicolons.

Each declaration includes a CSS property name and a value, separated by a colon.

Multiple CSS declarations are separated with semicolons, and declaration blocks are surrounded by curly braces.
```
## CSS Selectors

```
● Simple selectors (select elements based on name, id, class)
● Combinator selectors (select elements based on a specific relationship between them)
● Pseudo-class selectors (select elements based on a certain state)
● Pseudo-elements selectors (select and style a part of an element)
● Attribute selectors (select elements based on an attribute or attribute value)
```
### The CSS element Selector

```html
<!DOCTYPE html>
<html>
<head>
<style>
p {
  text-align: center;
  color: red;
} 
</style>
</head>
<body>

<p>Every paragraph will be affected by the style.</p>
<p id="para1">Me too!</p>
<p>And me!</p>

</body>
</html>
```
###The CSS id Selector    (Only)

```
The id selector uses the id attribute of an HTML element to select a specific element.

The id of an element is unique within a page, so the id selector is used to select one unique element!

To select an element with a specific id, write a hash (#) character, followed by the id of the element.
```
```
<!DOCTYPE html>
<html>
<head>
<style>
#para1 {
  text-align: center;
  color: red;
}
</style>
</head>
<body>

<p id="para1">Hello World!</p>
<p>This paragraph is not affected by the style.</p>

</body>
</html>
```
### The CSS class Selector   (Not Only)
```
The class selector selects HTML elements with a specific class attribute.

To select elements with a specific class, write a period (.) character, followed by the class name.
```
```
<!DOCTYPE html>
<html>
<head>
<style>
.center {
  text-align: center;
  color: red;
}
</style>
</head>
<body>

<h1 class="center">Red and center-aligned heading</h1>
<p class="center">Red and center-aligned paragraph.</p> 
<h1>Red and center-aligned heading</h1>
<p>Red and center-aligned paragraph.</p> 

</body>
</html>
```
### 
```
1.The CSS element Selector    p(無)//對應到tag---→h1、p、a(超連結)
2.The CSS id Selector         #paral(#)//對應到id---→<id="x"></p>-------<<<<套回--#x{   }
3.The CSS class Selector      .center(.)//對應到class---→<p class="x">-------<<<<套回--.x{   }
```
```超連結比較
<!DOCTYPE html>
<html>
<head>
<style>
p.center {
  text-align: center;
  color: red;
}
p#wolf {
  text-align: center;
  color: lightblue;
}
</style>
</head>
<body>

<h1 class="center">This heading will not be affected</h1>
<p class="center">This paragraph will be red and center-aligned.</p> 
<p>This paragraph will be red and center-aligned.</p> 
<p id="wolf">This paragraph will be red and center-aligned.</p> 
</body>
</html>
```
## *****
```
* 代表全部套用
h1, h2, p {
  text-align: center;
  color: red;
}
or
* {
  text-align: center;
  color: blue;
}
```
## CSS & HTML 註解
```
CSS
/* */
(不可用//)

HTML
<!--    -->
```
## CSS color
```
opacity----->透明度0.0--->1.0
rgba(red,green,blue,透明度)

(寫死的)
<div style="opacity:0.3;">
  <h1>30% opacity</h1>
</div>

(套用的)
<div class="second">
  <h1>30% opacity</h1>
</div>
```
## background image(背景)
```
 background-image: url("paper.gif");//背景檔案
 background-repeat: repeat-x;//重複X，不重複y
 background-repeat: no-repeat;//不重複
 background-position: right top;//擺放位置
```
```
<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
}
</style>
</head>
<body>

<h1>Hello World!</h1>
<p>W3Schools background image example.</p>
<p>The background image is only showing once, but it is disturbing the reader!</p>

</body>
</html>
```
```
<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  margin-right: 200px;
}
</style>
</head>
<body>

<h1>Hello World!</h1>
<p>W3Schools background no-repeat, set position example.</p>
<p>Now the background image is only shown once, and positioned away from the text.</p>
<p>In this example we have also added a margin on the right side, so the background image will never disturb the text.</p>

</body>
</html>
```
## Content
```
The layout in this section, often depends on the target users. The most common layout is one (or combining them) of the following:

1-column (often used for mobile browsers)
2-column (often used for tablets and laptops)
3-column layout (only used for desktops)
```
## CSS Border Style
```
The border-style property specifies what kind of border to display.

The following values are allowed:

dotted - Defines a dotted border
dashed - Defines a dashed border
solid - Defines a solid border
double - Defines a double border
groove - Defines a 3D grooved border. The effect depends on the border-color value
ridge - Defines a 3D ridged border. The effect depends on the border-color value
inset - Defines a 3D inset border. The effect depends on the border-color value
outset - Defines a 3D outset border. The effect depends on the border-color value
none - Defines no border
hidden - Defines a hidden border
The border-style property can have from one to four values (for the top border, right border, bottom border, and the left border).
```
## CSS Outline
```
｜ ————————————————————————————————————————————————————————————｜
｜                       Outline                               ｜
｜ ——————————————————————————————————————————————————｜        ｜
｜                       Border                      ｜        ｜
｜    ｜      ｜———————————————————————————｜        ｜        ｜
｜    ｜      ｜         Content           ｜        ｜        ｜
｜    ｜      ｜———————————————————————————｜        ｜        ｜
｜    ｜                 Border                     ｜         ｜
｜    ｜————————————————————————————————————————————｜         ｜
｜                       Outline                               ｜
｜ ————————————————————————————————————————————————————————————｜
```
## Text Alignment
```
text-align: center;
text-align: left;
text-align:  right;
```
## Text Decoration
```
text-decoration: none;
text-decoration: overline;
text-decoration: line-through;
text-decoration: underline;
```
## Text Indentation
```
text-indent: 50px;
```
### Letter Spacing
```
h1 {
  letter-spacing: 3px;
}

h2 {
  letter-spacing: -3px;
}
```
### Line Height
```
line-height: 0.8;
```
### Word Spacing
```
word-spacing: 10px;
```
### White Space
```
white-space: nowrap;
```
## CSS Font
```
small-caps—→小寫轉大寫，原本大寫會變更大
```
## CSS Lists

### Unordered Lists:
```    
● Coffee
○ Tea
● Coca Cola
○ Coffee
● Tea
○ Coca Cola
```
### Ordered Lists:
```
1. Coffee
2. Tea
3. Coca Cola
I. Coffee
II. Tea
III. Coca Cola
```
```
● unordered lists (<ul>) - the list items are marked with bullets
○ ordered lists (<ol>) - the list items are marked with numbers or letters
```
## posution,relative
```
<!DOCTYPE html>
<html>
<head>
<style>
div.relative {
  position: relative;
  left: 30px;
  border: 3px solid #73AD21;
}
</style>
</head>
<body>

<h2>position: relative;</h2>

<p>An element with position: relative; is positioned relative to its normal position:</p>

<div class="relative">
This div element has position: relative;
</div>

</body>
</html>

```
## position: absolute;
```
<!DOCTYPE html>
<html>
<head>
<style>
div.relative {
  position: relative;
  width: 400px;
  height: 200px;
  border: 3px solid #73AD21;
} 

div.absolute {
  position: absolute;
  top: 80px;
  right: 0;
  width: 200px;
  height: 100px;
  border: 3px solid #73AD21;
}
</style>
</head>
<body>

<h2>position: absolute;</h2>

<p>An element with position: absolute; is positioned relative to the nearest positioned ancestor (instead of positioned relative to the viewport, like fixed):</p>

<div class="relative">This div element has position: relative;
  <div class="absolute">This div element has position: absolute;</div>
</div>

</body>
</html>

```
## Descendant Selector
```
div p {
  background-color: yellow;
}
```
