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
## Tables 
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
## Form
```
<form>

	<!--The value tag will armazened the information inputed in url after the user click in button submit-->

	<h2>Sing In</h2>
		<h3>Name</h3>
			<input type="text" name="name"></input> 
		<h3>Password</h3>	
			<input type="password" name="pass">
		<input type="submit" name="but" value="Login">

	<h2>New Count</h2>

		<h3>H or M</h3> <!--The user have one single option-->
			<input type="radio" name="sex" value="M"> Masc.
			<input type="radio" name="sex" value="F"> Fem.

		<h3>Choice some:</h3> <!--The user have any options-->
			<input type="checkbox" name="fut" value="fut"> Basketbool
			<input type="checkbox" name="make" value="make"> Makes

		<h3>Where do you live?</h3>
			<select name="state"> <!--The user have one single option-->
				<option value="sp">SP</option>
				<option value="mg">MG</option>
			</select>

		<h3>Do you have some subject? Tell us:</h2>
		<textarea value="text"></textarea>
		<br>
		<input type="submit" name="sub" value="Create a new count">

</form>
```
**WebSite Lorem Ipsum**: Generate aleatory texts automatic in any languages.