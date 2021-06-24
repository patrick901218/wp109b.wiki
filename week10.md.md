# JS Browser BOM

## window
window 是物件

```js
window.innerHeight  /*獲得視窗高度*/
window.innerWidth  /*獲得視窗寬度*/
window.open() /*開啟新頁籤*/
window.close()  /*關閉頁籤*/
window.moveTo() /*移到某視窗*/
window.resizeTo() /*重新設定視窗大小*/
```

## Screen

```js
screen.width /*取得螢幕寬度*/
screen.height /*取得螢幕高度*/ 
```

## Location

```js
window.location.href /*取得超連結*/
window.location.hostname /*取得hostname(主葉面網址)*/
window.location.pathname /*取得pathname(主頁面之後的網址)*/
window.location.protocol /*取得protocol(如:http: or https:)*/
window.location.assign() /*跳轉道括弧內的網址*/
window.location.replace(window.location.href)/*刷新當前頁*/
window.location.replace()/*跳轉到括號內的網址*/
```
[參考網址](https://ithelp.ithome.com.tw/articles/10190062)

## History

```js
history.back() /*回上一頁*/
history.forward() /*到下一頁*/
```

## Popup Boxes

```js
alert('') /*警告視窗，顯示在''內的文字*/
confirm('') /*有確定或取消的警告視窗*/
prompt('') /*有輸入框的警告視窗，可以接收輸入框內的傳回值*/
/*也是利用/n換行*/
```
[詳細說明](https://www.w3schools.com/js/js_popup.asp)

[Timing Event](https://www.w3schools.com/js/js_timing.asp)
時間事件，可製作倒數、時鐘等...

# JS HTML DOM >>可以利用這個將網頁分部分，比較好修改

```js
/*取得三種不同分類的資料內容*/
document.getElementById(id)	
document.getElementsByTagName(name)	
document.getElementsByClassName(name)
```

```js
document.createElement(element)	 /*建立新的元素*/
```

```js
document.anchors/*取得所有超連結*/
document.body /*取的body的部分*/
document.cookie	/*取得記錄下來的快樂小餅乾*/
document.doctype /*取得文件的型態*/
document.documentElement  /*取得整個文件的元素*/
document.documentMode	/* 取得瀏覽器的模式*/
document.documentURI	/*取得網址*/
document.domain	/*取得網域*/
document.forms /*取得表單*/
```
[此處的w3school參考資料](https://www.w3schools.com/js/js_htmldom_document.asp)

## Elements
取得的元素都是以陣列的方式存取，若要提取出來，需要利用陣列中的內容提取法(x[0])
```js
document.getElementsByTagName("p"); /*取該標記的所有元素(這裡是p)*/
```

```js
let x = document.getElementById("main");
let y = x.getElementsByTagName("p");
/* 可利用此種方式取得main底下的p*/
```

```js
const x = document.querySelectorAll("p.class");/*取得class中的p*/
```

## Animation

```js
position: relative/*相對位置*/
而position: absolute/*絕對位置*/
而position: fix/*位置固定(指定位置裡不動)*/
```