For **create a div** element and **associate a id** for him:

In HTML file: 
```
<head>
      <script src="jquery-3.4.1.min.js"></script>
      <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
</head>
```

In JavaScript file: 
```
var newSquare = document.createElement("div");
$(newSquare).attr('id', 'divNumer'+i.toString());
```
For **capture the id** of div again, do:

```
var allDivs = document.querySelectorAll("div#main div"); //Request all divs inside div#main 

allDivs.forEach(function(input) {
  input.addEventListener('mouseover', function hover() {
    input.style.boxShadow = "0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.19)"; //The shadow will be put for him
    alert(this.id);
  });
```