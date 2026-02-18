
A great way to start simply using it, to learn the foundations of the language, is to practice it inside of the browser (console tab). 

# Operators

- `+` adding of course
- `/` dividing
- ``

# Tags

- `var` variable allows you to define whatever. The syntax is: `var somename = "somevalue"`
	These are then stored in those variables, which can be called by simply their names:
	![[Pasted image 20250407131003.png]]

- `console.log` basically prints the logs of a variable (it's value, "clown" in this case) to the console
	A reference to it would be the following:
	![[Pasted image 20250407132156.png]]

- `typeof` shows you the type of the variable's name 
	![[Pasted image 20250407132400.png]]
	![[Pasted image 20250407132435.png]]

- `prompt` requests user input
	![[Pasted image 20250407134707.png]]

- `.length` allows you to get the length of a variable	![[Pasted image 20250407140452.png]]
	![[Pasted image 20250407140420.png]]
	![[Pasted image 20250407140430.png]]
	![[Pasted image 20250407142742.png]]

- `.slice` The character it refers to. Requires **2** settings, the character it starts with, end it ends before.
	`name.slice(0,2)` would give back the first and second character of the value. In case of the var `m4t3y`, it would be `m4`
- `toUpperCase` Converts every character you set to Upper Case
- `toLowercase` Vica versa
- `Math.round()` "rounds" the numbers values. It means 7.5 will be 7 when its "rounded" 

# Functions

Basic function syntax
```js
function Makkantyu() {
...SomeCodeHere
}

Makkantyu() //calls the function
```


Storing variables in functions
```js
function Makkantyu(MakkanytuSize) { // stores the size of a Makkantyu
...MakkantyuScriptHere...
} 

Makkantyu(18)
```
You can add **different values** to it every time you're calling the function!


Dog age calculator (for demonstration)
```js
function Agecalc(DogAge) {

var RealDogAge = DogAge * 7;
alert(RealDogAge) 
}

Agecalc(5)
```
This sets the value `5` as the `DogAge`, which then will be multiplied by 7 and cause an alert




# Types

**strings**: any text message and character, needs to be stored inside `"`s
**integers**: numbers, they are **not** inside of `"`
**Boolean statements**: True and False