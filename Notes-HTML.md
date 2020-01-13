It is possible to show the pontuation in all navegators 
```
<meta charset="utf-8">
```
Edting texts:
```
<strong> bold </strong>
<em> italic </em>
<u> underline </u>
<strike> scratched <strike>
```
Ordened list:
```
<ol type="A, a, I, i"></ol>
```
Not ordened list:
```
<ul type="square, circle, disc"></ul>
```
Create **tables**: 
```
<table border="5" width="20%">
	<tr> <!--Create a line (1) -->

		<!--Head of table-->
		<th>Name</th> <!--Create a column (1) -->
		<th>Age</th> <!--Column (2) -->
		<th>Image</th>
	</tr>

	<tr> <!--Line (2) -->
		<td>Diana</td> <!--Column (1) -->
		<td>28</td> <!--Column (2) -->
		<td>
			<img src="../assets/illustrations/dog.png" width="10%">
		</td>
	</tr>

	<tr> <!--Line (3) -->
		<td >Lucas</td> <!--Column (1) -->
		<td>15</td> <!--Column (2) -->
		<td>
			<img src="../assets/illustrations/wateringcan.png" width="10%">
		</td>
	</tr>
	<tr> <!--Line (4) -->
		<td rowspan="2">Joana</td> <!--Column (1) -->
		<td colspan="2">22</td> <!--Column (2) and (3)-->
	</tr>
	<tr>
		<td colspan="2">Preenchendo 2 linhas </td>
	</tr>
</table>
```
**WebSite Lorem Ipsum**: Generate aleatory texts automatic in any languages.