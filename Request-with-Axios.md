Example about to do a request with lilibrary Axios

Don't forget import the file axios in html:

```
<script src="https://unpkg.com/axios/dist/axios.min.js"></script>
```

In JavaScript: 

```
//Request of type GET with Axios
for(var planta = 1; planta < 10; planta++){

axios.get("https://6nrr6n9l50.execute-api.us-east-1.amazonaws.com/default/front-plantTest-service/plant?id="+planta.toString())
		.then(function(response) { //If response was execute, then a action will be execute too
			console.log(response.data.name);
		})
		//If an error happen, other thing happen
		.catch(function(error) {
			console.warn(error);
		});
}
```