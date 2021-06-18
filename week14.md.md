# 第十四週筆記
## 網站佈局
### Basic Dropdown
```
<style>
.dropdown {
  position: relative;
  display: inline-block;
}

.dropdown-content {
  display: none;
  position: absolute;
  background-color: #f9f9f9;
  min-width: 160px;
  box-shadow: 0px 8px 16px 0px rgba(0,0,0,0.2);
  padding: 12px 16px;
  z-index: 1;
}

.dropdown:hover .dropdown-content {
  display: block;
}
</style>

<div class="dropdown">
  <span>Mouse over me</span>
  <div class="dropdown-content">
    <p>Hello World!</p>
  </div>
</div>
```
### Right-aligned Dropdown Content
```
.dropdown-content {
  right: 0;
}
```
### 超連結套件
*[vis.js](https://visjs.org/)
### map
```
var map;
function initMap() {
  map = new google.maps.Map(document.getElementById('map'), {
    center: {lat: 25.033408, lng: 121.564099 },
    zoom: 14
  });
```
### jQuery $
```
$代表jQuery

$("button continue").html("Next step.....")
呼叫jQuery抓取節點
取節點、修改節點的套件
```
### Event
```
Mouse Events	Keyboard Events	Form Events	Document/Window Events
click	keypress	submit	load
dblclick	keydown	change	resize
mouseenter	keyup	focus	scroll
mouseleave	 	blur	unload
```
### 超連結數學式
*[MathJax](https://www.mathjax.org/)
*[markdown-it](https://www.npmjs.com/package/markdown-it)


```
好複雜喔
期末作業不知道寫不寫得出來
``` 


