# 第二周筆記
## 超連結
* [色彩](https://zh.wikipedia.org/wiki/HSL%E5%92%8CHSV%E8%89%B2%E5%BD%A9%E7%A9%BA%E9%97%B4?fbclid=IwAR2Ybst3b9bfNdP2-6L1EuWKnCqtf4Pp5a12Aneh5wvH7fEZZcR7WzE7knY)

* [HTML教學](https://www.w3schools.com/html/default.asp?fbclid=IwAR2rW_1ZLYNgR0qZeWczP9Qqw-BSq9Z2aV8iawJQOC1LfbqXmSL21x8Bcqs)

* [CSS盒子模型](https://www.w3schools.com/css/css_boxmodel.asp?fbclid=IwAR2rW_1ZLYNgR0qZeWczP9Qqw-BSq9Z2aV8iawJQOC1LfbqXmSL21x8Bcqs)

* [特殊符號表](https://dev.w3.org/html5/html-author/charref?fbclid=IwAR0R3BOSHPEg6kA4K733XnMtaTF9oJQkmAwcZfDMhqaW1a47QfewZ_zDUx0)

* [Html Input Types](https://www.w3schools.com/html/html_form_input_types.asp)

* [色彩筆記](color.md)
<!DOCTYPE html>
<html>
<body>

<h2>The style Attribute</h2>
<p>The style attribute is used to add styles to an element, such as color:</p>

<p style="color:#ff0000;">This is a red paragraph.</p>

</body>
</html>


```html
<!DOCTYPE html>
<html>
<body>

<h2>The style Attribute</h2>
<p>The style attribute is used to add styles to an element, such as color:</p>

<p style="color:#ff0000;">This is a red paragraph.</p>

</body>
</html>
```
#不是個好做法 建議寫在CSS區塊裡面 可以整個區塊染色
<br><br><br><br>
## 超連結
超連結的網頁建議加雙引號 雖在HTML裡面都可以用 但可減少出錯頻率
```html
<a href="https://www.w3schools.com/html/">Visit our HTML tutorial</a>

<a href=https://www.w3schools.com/html/>Visit our HTML tutorial</a>
```
上者為佳
## pre
<!DOCTYPE html>
<html>
<body>

<p>The pre tag preserves both spaces and line breaks:</p>

<pre>
   My Bonnie lies over the ocean.

   My Bonnie lies over the sea.

   My Bonnie lies over the ocean.
   
   Oh, bring back my Bonnie to me.
</pre>

</body>
</html>


```html
<!DOCTYPE html>
<html>
<body>

<p>The pre tag preserves both spaces and line breaks:</p>

<pre>
   My Bonnie lies over the ocean.

   My Bonnie lies over the sea.

   My Bonnie lies over the ocean.
   
   Oh, bring back my Bonnie to me.
</pre>

</body>
</html>
```
加了pre就會不格式化 怎麼打就長怎麼樣
<br><br><br><br>
## STYLE
<!DOCTYPE html>
<html>
<body>

<p>I am normal</p>
<p style="color:red;">I am red</p>
<p style="color:blue;">I am blue</p>
<p style="font-size:50px;">I am big</p>

</body>
</html>

```html
<!DOCTYPE html>
<html>
<body>

<p>I am normal</p>
<p style="color:red;">I am red</p>
<p style="color:blue;">I am blue</p>
<p style="font-size:50px;">I am big</p>

</body>
</html>
```

原本應顯示 一般 紅色 藍色 大字<br>
此處顯示不出來<br>
forn-family 字體<br>
background-color 背景顏色<br>
rgba a=透明度<br>