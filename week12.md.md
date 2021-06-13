# 第十二週筆記

## HTML DOM（文檔對像模型）
```
● JavaScript 可以改變頁面中的所有 HTML 元素
● JavaScript 可以更改頁面中的所有 HTML 屬性
● JavaScript 可以更改頁面中的所有 CSS 樣式
● JavaScript 可以刪除現有的 HTML 元素和屬性
● JavaScript 可以添加新的 HTML 元素和屬性
● JavaScript 可以對頁面中所有現有的 HTML 事件做出反應
● JavaScript 可以在頁面中創建新的 HTML 事件
```

## 什麼是DOM？

```
DOM 是 W3C（萬維網聯盟）標準。

DOM 定義了訪問文檔的標準：

“W3C 文檔對像模型 (DOM) 是一個平台和語言中立的界面，它允許程序和腳本動態訪問和更新文檔的內容、結構和样式。”

W3C DOM 標準分為 3 個不同的部分：

● 核心 DOM - 適用於所有文檔類型的標準模型
● XML DOM - XML 文檔的標準模型
● HTML DOM - HTML 文檔的標準模型
```

## 什麼是 HTML DOM？
```
HTML DOM 是 HTML 的標準對像模型和 編程接口

● 作為對象的 HTML 元素
● 所有 HTML 元素 的屬性
● 訪問所有 HTML 元素的方法
● 所有 HTML 元素的事件
換句話說：HTML DOM 是關於如何獲取、更改、添加或刪除 HTML 元素的標準。
```

## JavaScript HTML DOM 文檔
### 查找 HTML 元素
```
Method	                                Description
document.getElementById(id)	        Find an element by element id
document.getElementsByTagName(name)	Find elements by tag name
document.getElementsByClassName(name)	Find elements by class name
```
### 更改 HTML 元素
```
Property	                        Description
element.innerHTML =  new html content	Change the inner HTML of an element
element.attribute = new value	        Change the attribute value of an HTML element
element.style.property = new style	Change the style of an HTML element

Method	                                Description
element.setAttribute(attribute, value)	Change the attribute value of an HTML element
```
### 添加和刪除元素
```
Method	                                Description
document.createElement(element)	        Create an HTML element
document.removeChild(element)	        Remove an HTML element
document.appendChild(element)	        Add an HTML element
document.replaceChild(new, old)	        Replace an HTML element
document.write(text)	                Write into the HTML output stream
```
### 添加事件處理程序
```
Method	Description
document.getElementById(id).onclick = function(){code}	Adding event handler code to an onclick event
```
## JavaScript HTML DOM 事件監聽器
### The addEventListener() method
```
The addEventListener() method attaches an event handler to the specified element.

The addEventListener() method attaches an event handler to an element without overwriting existing event handlers.

You can add many event handlers to one element.

You can add many event handlers of the same type to one element, i.e two "click" events.

You can add event listeners to any DOM object not only HTML elements. i.e the window object.

The addEventListener() method makes it easier to control how the event reacts to bubbling.

When using the addEventListener() method, the JavaScript is separated from the HTML markup, for better readability and allows you to add event listeners even when you do not control the HTML markup.

You can easily remove an event listener by using the removeEventListener() method.
```
## Syntax
```
element.addEventListener(event, function, useCapture);


The first parameter is the type of the event (like "click" or "mousedown" or any other HTML DOM Event.)

The second parameter is the function we want to call when the event occurs.

The third parameter is a boolean value specifying whether to use event bubbling or event capturing. This parameter is optional.
```
## JavaScript HTML DOM Navigation
### DOM Nodes
```
● The entire document is a document node
● Every HTML element is an element node
● The text inside HTML elements are text nodes
● Every HTML attribute is an attribute node (deprecated)
● All comments are comment nodes
```
###  Node Relationships
```
● The entire document is a document node
● Every HTML element is an element node
● The text inside HTML elements are text nodes
● Every HTML attribute is an attribute node (deprecated)
● All comments are comment nodes
```

### Node Relationships
```
● In a node tree, the top node is called the root (or root node)
● Every node has exactly one parent, except the root (which has no parent)
● A node can have a number of children
● Siblings (brothers or sisters) are nodes with the same parent
```







