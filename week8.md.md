# JavaScript 物件與類別

let和var的區別 let的作用範圍只在block，而var是在整區生效。 EX:
```js
function varTest() {
  var x = 1;
  {
    var x = 2;  // 這裡的 x 與 function 區塊內部的 x 是一樣的，因此會影響 function 區塊內所有的 x
    console.log(x);  // 2
  }
  console.log(x);  // 2
}

function letTest() {
  let x = 1;
  {
    let x = 2;  // 這裡的 x 與 function 區塊內部的 x 是不同的，只會作用在這層 block 區塊中
    console.log(x);  // 2
  }
  console.log(x);  // 1
```

物件導向的好處是可以比較好看，好統整。

# 物件導向有很多特性
## 封裝 (Encapsulation) 繼承 (Inheritance) 多型 (Polymorphism)

```
子類別需要在constructor()中呼叫super()來使用父類別的建構函(constructor)
有一點像共用事件
super() 只能在constructor()中執行
```
class語法和C++的class語法相近