## Working with id in JS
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

## Get the value inserted by user in tag input 

In HTML file: 
```
<div id = "from" onsubmit="return false;">
	<form action="/action_page.php">
		<p id="name">Name</p>
			<input type="text" placeholder="Crazy Plant Person" id="name"></input>
		<p id="email">Email</p>
			<input type="text" placeholder="plantperson@email.com" id="email"></input>

		<button id ="send" onclick="sendDadas();">send</button>
	</form>

</div>
```

In JS file:

```
function sendDadas() {
    var input = document.querySelector("input#email").value;
    alert(input);
}
```