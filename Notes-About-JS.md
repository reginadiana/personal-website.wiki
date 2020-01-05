# JavaScript - NodeList (DOM)

When we request for some elements in CSS with **document.querySelectorAll()**, they return a type of list known as **NodeList** that contains all elements finded. 

We can to read this elements using **loop for**, but, **only this**.

Example:
***
var nodes = document.getElementsByTagName('p'); <br>

for (var i = 0; i < nodes.length; ++i) {<br>
    console.log(nodes[i]);<br>
}<br>
***
