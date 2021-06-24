# CSS Responsive

## RWD(Responsive web desinged) intro
這個是響應式的網站設計，根據不同裝置做出不同顯示方式
主要是用下面的方式:
```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
@media only screen and (max-width: 600px) {
  /* For tablets: */
//響應式的變化寫在裡面
}
@media only screen and (max-width: 768px) {
  /* For desktop: */
//響應式的變化寫在裡面
}
```
前面的@media是專門給手機，平板，有螢幕用的。
也有@printer不過很少用

# CSS Grid

## CSS Grid
Grid layout是比較新的寫法，通常搭配div來做使用

# CSS SASS
如果要寫大網站，或是很複雜的CSS，可以用這個套件，比較好維護，可以宣告變數。
這個必須要經過編譯，才可以轉成CSS。

可以在VScode裡面打下面的指令行安裝:

```
npm install -g sass       //用node.js安裝
choco install sass        //用choco安裝
brew install sass/sass/sass //make電腦安裝
```
如果安裝好了，要編譯就打以下指令
```
sass source/stylesheets/index.scss build/stylesheets/index.css
```
可以寫.sass版本的code和.scss的code。

sass不寫{}或;之類的符號，而scss需要，感覺scss可讀性較高