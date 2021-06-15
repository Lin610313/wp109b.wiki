#第一週筆記

##超連結

```html
<!DOCTYPE html>
<html>
<body>

<h1>HTML Links</h1>

<p><a href="https://www.w3schools.com/">Visit W3Schools.com!</a></p>

</body>
</html>
```

##markdown

*[維基百科範例](markdown1.md)

```md
# 一级標題

## 二级標題

段落以空白行分隔。

行末兩個空格  産生斷行。

文本屬性：_斜體_、
**粗體**、`等寬字型Monospace`。

水平線：

---

列表：

  * 張三
  * 李四
  * 王二

編號列表：

  1. 不論
  2. 三七
  3. 二十一

[連結](http://example.com)

![圖](Icon-pictures.png "icon")

> Markdown使用電郵用字元「>」來引用。

行間<abbr title="Hypertext Markup Language">HTML</abbr>亦受支援。

```

##git

*[git範例](git1.md)

```md
下載專案
$ git clone https://github.com/xxxxxxx/xxx.git

將專案推回
$ git add -A
$ git commit -m "xxxxxxxx" /*xx以英文標示*/
$ git push origin main

如果你是第一次在自己電腦上用git push，那麼必須要先設定自己的電子郵件和名稱，名字必須是github上的帳號。
$ git config --global user.email "xxxxx@gmail.com"
$ git config --global user.name "xxxxx"

```

````
cd wp109b/
git add -A
git commit -m"add 檔案名 folder"
git push origin main

```