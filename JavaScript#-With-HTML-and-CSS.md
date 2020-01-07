For create a div element and associate a id for him:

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
