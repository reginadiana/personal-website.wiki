# JavaScript - NodeList (DOM)

When we request for some elements in CSS with **document.querySelectorAll()**, they return a type of list known as **NodeList** that contains all elements finded. 

We can to read this elements using **loop for**, but, **only this**.

Example:
```
var nodes = document.getElementsByTagName('p'); <br>

for (var i = 0; i < nodes.length; ++i) {<br>
    console.log(nodes[i]);<br>
}<br>
```

For to do same modification, I find this solution:

```
var inputs = document.querySelectorAll("div#main div"); //Request all divs inside div#main <br>

inputs.forEach(function(input) { <br>
  input.addEventListener('mouseover', function hover() { <br>
    input.style.background = '#D46855'; <br>
  }); <br>

  input.addEventListener('mouseleave', function leave() { <br>
    input.style.background = '#81D455'; <br>

  }); <br>
}); <br>
```
