# JavaScript - NodeList (DOM)

When we request for some elements in CSS with **document.querySelectorAll()**, they return a type of list known as **NodeList** that contains all elements finded. 

We can **to read** this elements using loop for, but, only this.

Example:
```
var nodes = document.getElementsByTagName('p'); 

for (var i = 0; i < nodes.length; ++i) {
    console.log(nodes[i]);
}
```

For to do same **modification**, I find this solution:

```
var inputs = document.querySelectorAll("div#main div"); //Request all divs inside div#main <br>

inputs.forEach(function(input) { 
  input.addEventListener('mouseover', function hover() { 
    input.style.background = '#D46855'; 
  }); <br>

  input.addEventListener('mouseleave', function leave() { 
    input.style.background = '#81D455'; 

  }); 
}); 
```
