# Tags

`<center>` centralizes the text `</center>`
`<font>` allows you to set the font size and color `</font>`

# Parameters
`alt=""` sets the format of the element (whether an Img or anything)
`height=""` sets the height of the element in pixels
`width=""` sets the width of the element in pixels
`size=""`
`color=""`

# Style Sheet
```html
<style>
	h1 {
	color: grey;
	display: flex;
	justify-content: center;
	}
</style>
```
 
This would set every **h1** attribute to grey (or whatever else you'd add as a style)

You can change the `h1` to every other working tag

Another more relevant way, is to create a new **Style** folder, and a style file. You can link that, buy 

`<link rel="stylesheet" href="style/style.css">`

```style.css
h1 {
	padding-left: 50px;
}
```

## Classes

If you don't want to set the style to every `h1` (as the example above), you can create **classes**. 

This is done by setting it's name, starting with a dot, in the CSS file
```style.css
.cimkek {
	color: black;
	display: flex;
	justify-content: center;
}
```


And if you want to use it on anything, you can set it's class in the **html** file

`<p class="cimkek">Cimkek style will be applied to this paragraph<p>`

