# JavaScript HTML DOM

[w3school DOM](https://www.w3schools.com/js/js_htmldom.asp)

[感覺蠻重要的地方](https://www.w3schools.com/js/js_htmldom_document.asp)

[submitted form data](https://www.w3schools.com/js/tryit.asp?filename=tryjs_dom_form_elements)
```js
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript HTML DOM</h2>
<p>Finding HTML Elements Using <b>document.forms</b>.</p>

<form id="frm1" action="/action_page.php">
  First name: <input type="text" name="fname" value="Donald"><br>
  Last name: <input type="text" name="lname" value="Duck"><br><br>
  <input type="submit" value="Submit">
</form> 

<p>These are the values of each element in the form:</p>

<p id="demo"></p>

<script>
const x = document.forms["frm1"];
let text = "";
for (let i = 0; i < x.length ;i++) {
  text += x.elements[i].value + "<br>";
}
document.getElementById("demo").innerHTML = text;
</script>

</body>
</html>
```

[JavaScript can Change HTML](https://www.w3schools.com/js/js_htmldom_html.asp)
## 顯示時間
```js
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
document.getElementById("demo").innerHTML = "Date : " + Date();
</script>

</body>
</html> 
```

## Module

## Storage

## Canvas