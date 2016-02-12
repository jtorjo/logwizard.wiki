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

	[line]
	cell
	format=courier new/#800000/#F0F0F0
	align=right
	
	[all]
	format
	time.format_time=MM/dd HH:mm:ss,fff
	
	[msg]
	format
	number.color=darkred
	regex.expr=(?<=\[).*(?=\])|(?<=\().*(?=\))|(?<=\{).*(?=\})
	regex.format=lighter
	alternate.row_count=5
	alternate.color=#fbfdf9
	
	[level]
	picture
	pic=info->icons\level\info.png
	pic2=error->icons\level\error.png
	pic3=fatal->icons\level\fatal.png
	pic4=debug->icons\level\debug.png
	pic5=warn->icons\level\warn.png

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

### format

### cell

### picture
