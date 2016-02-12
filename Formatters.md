# Editing Column Formatting

Your logs can look so much nicer now! The idea is for each cell to show, visually, as much information as possible. Just like one of those nice IDEs we love. For instance, isn't it nice to view the line numbers in a clear fashion, different from the rest of the log? And have the information show as non-intrusive, but still powerful? Like, the selected line, show it just a bit darker, and with a nice arrow on the line itself - nothing else.

That's what Column Formatters do. They take the information in each cell, and make it **pretty**.

## Syntax 

For a given log, you edit all the Custom Formatters at once. I've created a simple syntax, so the process is seamless and quite powerful:

	[column_name1]
	formatter_name1
	property11=value11
	property12=value12
	...
	[column_name2]
	formatter_name2
	property21=value21
	propertyp22=value22
	...

The `column name` is what the name says - the name of the column:
- `all` means: apply to all columns. An easy way to apply a formatting everywhere
- `msg` refers to the **Message** column
- `thread` refers the the **Thread** column, and so on. Just remember to write it in lowercase

### Syntax Example

	[all]
	format
	time.format_time=MM/dd HH:mm:ss,fff
	
	[msg]
	format
	number.color=darkred
	regex.expr=(?<=\[).*(?=\])|(?<=\().*(?=\))|(?<=\{).*(?=\})
	regex.format=lighter
	
	[level]
	picture
	pic=info->icons\level\info.png
	pic2=error->icons\level\error.png

### Formatter Order

The Formatters are applied **in the order you write them**. Most of the time, you don't need to worry about that. 

There are times when you do need to clearly specify it. For instance, say you want to write numbers in red. But you also have a regex that transforms some specific numbers into violet. In this case, 
* if the regex is run first, then all numbers will be written in red
* if the regex is run last, then your specific numbers will be written in violet

### Instant Preview

The really cool stuff is that you have instant preview as you specify the Formatters:
- Any mistake you make is shown in red at the bottom
- Anything you do takes effect instantly, so you know if your regexes are correct the instant you write them
- The Preview is from the rows surrounding your currently selected row. This way, if you have some complicated formatting to apply, just go to where that would take effect, do your editing until your formatting suits your needs
- You can resize the 'Edit Column Formatters' window to see a bigger Preview, if you wish

## Available Column Formatters

Here are the available Formatters you can use:
* `format` : general formatting: regexes, abbreviations, numbers (see below). Note that you can apply formatting to parts of the text
* `cell` : apply some formatting to the whole cell
* `picture` : transform information info pretty pictures
* `stack_trace` and `xml` - not implemented yet. Let me know if you wish some cool formatting of your own.

### .format properties

Any property name that ends in format has an easy and flexible syntax: `a/b/c...` It specifies some formatting to be applied to some text.

`a`, `b`, `c`, can be any of:
* **bold**, **italic**, **underline** - make the font bold, italic or underline
* **darker**, **lighter** - make the foreground color a bit darker or lighter
* **darker-bg**, **lighter-bg** - make the background color a bit darker or lighter
* **#color** - set the color. If it's the first occurrence, it's the foreground. The second occurrence is the background. To force a color to be background, just add an extra #, like **##color**
* **font name**
* **font size**

Examples:
* `darker/12/italic` - format the text italic, 12pt, and darker than is (relative to how the normal color would be)
* `tahoma/9/red` - make the text red, 9pt, Tahoma
* `arial/11/darker/italic` - make the text Arial, 11pt, italic and darker than it would b
### .color properties

When a property relates to the color, here's how you can specify the value:
* known-color - we have some regular known colors, such as red, blue, green, cyan, yellow. They can also be prefixed by `dark` or `light`, such as darkred, lightblue
* #rrggbb - specify the color in Hexa, red-green-blue
* ##rrggbb - this specifies the color is meant to be the background

Examples:
* `red`
* `lightblue`
* `#FF00BB`
* `##CC00BB`

### format

`multiline.multi=0 or 1`
`multiline.separator`
`multiline.alternate_format`
`multiline.separator_format`


`all.`

`date.`
`time.`
`compare-n`
`number`
`alternate`
`regex`
`abb`


### cell

### picture
