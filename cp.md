Tag: c#, .net, logging, intermediate, log viewer

# LogWizard - Log Viewing made easy!

I created LogWizard to help anyone that really needs to deal with logs in order to hunt down bugs and/or issues that happen somewhere else (read = at customer site).

My team and I have created a rather large piece of software that is running on thousands of machines every day. Our customers, when they encounter an issue, send us their logs. The software is pretty big, we run 10+ threads, we log a lot of information, and parsing through it is pretty complex. Focusing on a certain issue (the customer's) has always been rather complicated. 

The first thing we wanted was to identify common issues/problems at the blink of an eye - open the log, and have some crafted views that would show us instantly details if and when a common issue occurred.

The second thing was the exact opposite - if there are some issues that should never happen but did, we would want to know about it as well - once again, instantly.

![Common vs Uncommon](https://github.com/jtorjo/logwizard/blob/master/images/cp/11.jpg)

## Logging - as much as possible

When it comes to logging, it's a constant battle - as to what to log, and what not to log. You're never sure if the log message you're just about to turn off would end up being useful when run at the customer site. So why not log it? Unless that log message will clog your log file with tens of megabytes, it's probably a good idea to log it - and filter it out from within LogWizard (you can always go back to seing it at any time).

You should always log as much as possible, and the use LogWizard to create views (filters) for what you want to focus on.

![Start](https://github.com/jtorjo/logwizard/blob/master/images/cp/01.jpg)



## It's a Log Viewer - so lets create some Views!

At the core of LogWizard is the concept of a View. The View is just what the name suggests - a filtered subset of the existing log (file) that you are looking at. A View is a combination of Filters, each yielding some information. The Filters are OR-ed, and all the lines that match them are shown in the View. The first filter that matches gives the color of the line - it's a very easy way to distinguish the importance of each information.

![Log Viewer - Views](https://github.com/jtorjo/logwizard/blob/master/images/cp/02.jpg)


As you get used to LogWizard, you'll use the color filter more and more - it's sooo powerful! And as you'll see, editing/adding/removing filters is easy, thus you can tweak colors on/off as your application gets developed. 

What's more important is that as your focus changes, your Views don't have to get lost. Say you move to work on a different module of your application. Leave your existing View as is (maybe you'll need it later!), create a new View with what interests you at this time - and go from there.

You can also create Views for rare-occuring events - just so that you are notified if they ever happen. This is a very important feature. For example, I have View that shows me User-Interface Notifications, Errors, and Fatal Errors. When I open a log from a customer, the first thing I look at is - how many lines are in that view? If too many, that's the first thing I check.

![Viewing Errors](https://github.com/jtorjo/logwizard/blob/master/images/cp/03.jpg)

Another View you could find useful is an overview of how the application is behaving. This is clearly dependant on your application - but you can log your application's start (version, when it started, where it was installed, etc.), the modules it's running, how much CPU is using, how your application ended and so on. When you get a log from your customer, this will give you just that - an overview of what you would want to ask the customer.

![Init/Exit](https://github.com/jtorjo/logwizard/blob/master/images/cp/04.jpg)



## A deeper look at LogWizard - On/Off switches

I developed LogWizard to show you as much information as possible - at any time, you can choose to remove any clutter information you don't care about. Here are all the panes available in Log Wizard:

![All Panes](https://github.com/jtorjo/logwizard/blob/master/images/cp/05.jpg)

1. Filter Pane (Left Pane)- This contains all the Filters in the Current View. It enables editing filters and to easily enable/disable them.
2. Source Pane (Top Pane) - This contains information about the Log Source - the file name, its line syntax, and what template to apply (the template contains all the Views that are shown). These are all advanced topics - and you'll very seldom need them. One thing to note is when you want to change the name of the current View. You will toggle this Pane ON, and you will notice below the tabs, the label "View" and a text box with the name of the current View - just type in there whatever you want to change the View to. Then select a line in the View (in other words, move focus away from the text box), then toggle the Pane OFF.
3. Current View Pane (Middle Pane) - This contains the current View.
4. Full Log Pane (Right Pane) - This contains all lines in the Log. As an added bonus, you'll see the "View(s)" column - which for each line, shows what Views match it. It can be very useful when you find a culprit line and you want to see what happened before and after it.

You will usually want to see at most two panes: The Current View Pane and/or The Full Log Pane. Say Hi to Toggling Hotkeys:
- 'F' - Toggle Filter Pane ON/OFF
- 'S' - Toggle Source Pane ON/OFF
- 'L' - Toggle Current View Pane/Full Log Pane (rotate between CV-only <-> CV/FL <-> FL-only)
- 'T' - Toggle Title ON/OFF. If you toggle this OFF, I remove the title + border + the lower pane where History and a few buttons are shown.

(Note: Toggle Hotkeys work only when focus is not on a text box. Otherwise, they work as normal keys). Here's LogWizard with only the Current View Pane shown:

![Current View Only](https://github.com/jtorjo/logwizard/blob/master/images/cp/06.jpg)


## Editing Filters

To Edit the filters in the current View, first make sure the Filter Pane is shown (if it's not shown, toggle it on with 'F' hotkey). When you drag-and-drop your first log file, it will have no views. The current View will show ALL lines. At this point, you'll want to filter what messages you want to see in this View. 

You can add as many Filters as you want. Filters are matched top-down, and the first filter that matches will decide the color of the line (this also means that the Filters are OR-ed - if any filter matches, it will be shown in the current View). 

To add/remove filters, you have the '+' and '-' buttons. Each Filter can consist of several lines. Each line can be:
- a condition that needs to match
- a comment (starts with #)
- extra information about the filter (such as, color or if case-insensitive)

In order for the filter to match, ALL conditions must yield true. So, within a filter, conditions are AND-ed. This also answers the question - what if I want my filters AND-ed? Simple, just make a new filter, and add there all the conditions you want AND-ed.

Condition lines are like this:
$[part-of-line] [condition] [text]

$[part-of-line] can be any of :
- $level - the category of the message (such as, INFO, DEBUG, ERROR, etc)
- $msg - the message 
- $file - the file where the message was logged from (only if you're logging this)
- $func - the function where the message was logged from (only if you're logging this) 
- $class - the class where the message was logged from (only if you're logging this)
- $ctx1, $ctx2, $ctx3 - extra context (depending on your log, you can decide to log extra information, such as - the module where the message is coming from)

[condition] is any of:
- = - matches if it's equal to the given text
- != - matches if it's not equal to the given text
- startswith - matches if it starts with the given text
- !startswith - matches if it doesn't start with the given text
- contains - matches if it contains the given text
- !contains - matches if it doesn't contain the given text
- any - matches if the text contains any of the subexpressions in the given text. Each subexpression is - separated by "|". Example: $msg any Kaspersky|Norton|Avg
- none - matches if the text contains none of the subexpressions in the given text. Each subexpression is separated by "|". Example: $msg none Kaspersky|Norton|Avg

Extra information lines:
- color fg [bg]
- case-insensitive

The color line specifies what color to apply if the filter matches. The colors are in the #RRGGBB syntax, and some of the known colors are recognized. So you can say things like 'color red', 'color darkred', 'color #ee0022'. 

By default, the filter is case-sensitive. If you want it to be case-insensitive, just add a line saying 'case-insensitive'.

Example:  
case-insensitive  
$msg contains kaspersky  
$msg startswith process  
color green

This will create a case-insensitive filter that matches all lines that start with 'process' and contain 'kaspersky'. It will show all lines matching it in green color.

Finally, I added two more buttons: ToC / FromC (= To Clipboard / From Clipboard). ToC will copy ALL the filters from the current View to clipboard, and FromC will paste them. Say you have a colleague and you want to "send him" your current View - copy it to cliboard, send it to him. He'll paste it and voila - he's got the same View as yours!



## Hotkeys

I'm a developer - mouse is too slow. I want to do as much as possible with keys - hotkeys. As I've explained above: the 'F', 'S', 'L', 'T' - toggle the Panes ON/OFF.

In addition to that:
- Ctrl-[Right], Ctrl-[Left] - navigate between the Views (tabs).
- Tab/Shift-Tab - navigates between Panes - rotates between Current View Pane, Full Log Pane, Filters Pane/Filters List, Filters Pane/Current Filter (text box)
- Ctrl-F/F3/Shift-F3 - Search for text within the Current View
- Ctrl-G - Go to Line/Time
- Ctrl-C/Ctrl-Shift-C - Copy to Clipboard (copies Just the Message Part/The Full Line)
+/- - Increase/decrease the Font size
- Ctrl-F2 - Toggle Bookmark (Mark/Unmark line as Bookmark). Note: Bookmarks are shown in all Views.
- F2/Shift-F2 - Go to Next/Previous Bookmark
- Ctrl-Shift-F2 - Clear all Bookmarks.
- M - Toggle Showing Message-Only. Press it once to show you only the Message column (stripping away Line, Time, Date, etc. columns). Press it again to bring all columns back.
- F5 - Refreshes the current View
- H - Toggle History. Press it once to get focus into the History combo, to allow you to select a previous log. Press it again to get back to where you were before.



## Find

If you want to search within your Current View or Full Log, just press Ctrl-F. It's a rather straightforward dialog. One thing to note is that it will mark all lines containing the text with a slightly darker background, and you can also move to the next/previous line containing the text with F3/Shift-F3.

Here's how searching for "Lampetia" would look like:
![Searching](https://github.com/jtorjo/logwizard/blob/master/images/cp/07.jpg)

To end the Find (thus, un-marking all lines containing the text), just press Escape.



## Go To Line/Time

![Goto](https://github.com/jtorjo/logwizard/blob/master/images/cp/08.jpg)

It's the usual Ctrl-G, with a few twists:
- if it's a number, I interpret it as a line, and go to the closest line (since your current View might not contain the exact line)
- if it's a time ([hh:]mm:ss[.fff]), I interpret it as a time, and go to the closest time there is
- if it's prefixed by + or -, I interpret this as relative to the selected line. Such as '+10' goes 10 lines after, '-3:5' goes 3 minutes and 5 seconds below.



## Real-time Monitoring

Of course, LogWizard monitors the file constantly. As soon as new information is appended to the log, you see it instantly. And you see which Views contain new lines (except for the current View) - the View names turn to bold - which is what you'd expect. 

![Real-time](https://github.com/jtorjo/logwizard/blob/master/images/cp/09.jpg)


And if you re-write the file, LogWizard instantly restarts from scratch - thus, when debugging, you can monitor your log file - not having to worry each time the log gets re-written.

Even more, I have added an option - "Bring to Top on Restart". If you check it, it will bring LogWizard to the top when the log file gets re-written. 

The idea behind this is that usually, your IDE takes 100% of your screen, and for example, when debugging with Visual Studio, you'll look at Output window (which is docked somewhere). You would then resize LogWizard to be cover the Output Window, toggle the Title OFF, and everytime you restart debugging, LogWizard pops up where you would expect:

![Real-time App Restart](https://github.com/jtorjo/logwizard/blob/master/images/cp/10.jpg)

This way, when debugging, you can easily focus on the information you want.



## Remember My Settings / Auto-Saving

I've made LogWizard to automatically save everything you do - any filter you modify, any view you add/delete/edit, everything is automatically saved and remembered.

Every Pane you've shown/hidden - LogWizard remembers it, and will show it in the same way next time you open it.

The log file you viewed last is opened by default. All the log files you've viewed - are kept in history. Change a setting, it's automatically saved.

All you need to do is - focus on Viewing your logs.



## The Hard Core stuff

You probably won't need to know the following - but just in case you're wondering...


### LogWizard Templates (Advanced)

The Template decides the Views you see and what filters each View has. The default template is boringly called 'Default'. You can however create more templates to match different types of logs. 

Say you work with 3 applications. Very likely, you'll want a template per application (each application will have its own Views).

To create a new template, you will toggle the Source Pane ON ('S' hotkey) and press the '+' next to the template. When choosing a name for the template, note that the template with automatically match any files containing that name. So, 'Pidgin' template will automatically match the 'Pidgin001.log'.

Most applications have a certain prefix to the log name. The template name should be just that prefix - an easy way for LogWizard to automatically select and use that template. Otherwise, once you're viewing a log, you can at any time select a different template.

You can copy the full template to clipboard ('ToC') or paste it from clipboard ('FromC') - so that you can easily share the way you View your log with your colleagues.


### Logging Syntax (Advanced)

Another thing you can specify for a Template, is the syntax of the log files that belong to it. By default, LogWizard tries to automatically guess the file syntax. In case it guesses it wrong, you can manually set it. The syntax goes like this:
$part-of-line1[start,end] $part-of-line2[start,end] ... $part-of-lineN[start,end] $msg[start]

$part-of-line can by any of: 
- $msg - the logged message itself. This must always be last
- $date - Date of the message
- $time - Time of the message
- $level - Level (INFO, DEBUG, ERROR, FATAL, etc)
- $file - file:line the message was logged from (in case you're logging it)
- $func - Function the message was logged from (in case you're logging it)
- $class - Class the message was logged from (in case you're logging it)
- $ctx1 - Extra contextual information about the message (in case you're logging it)
- $ctx2 - Extra contextual information about the message (in case you're logging it)
- $ctx3 - Extra contextual information about the message (in case you're logging it)

The start and end can be any of:
- a number (the index in line where the part-of-line starts or ends)
- a string (where the part-of-line starts or ends). It is not considered part of the message.

Example:  
"$time[0,12] $ctx1[13,10] $level[24,5] $class[' ','- '] $msg"

Will correctly parse this line:  
"11:06:13,944 main       DEBUG TNControls.ls_util - load_save - on_change not implemented - enable_vision"

as 
- time = 11:06:13,944
- ctx1 = main
- level = DEBUG
- class = TNControls.ls_util
- msg = load_save - on_change not implemented - enable_vision



## It's BETA

As of this time - 31st of August 2015 -, LogWizard is BETA. I welcome any feedback/suggestions you may have. In case you notice any issue, please let me know and I'll do my best to fix ASAP.

There are quite a few things I want to improve in time:
- Memory footprint
- Synchronizing colors: the Full Log should show the same color as the Current View - at this time, the Full Log shows the lines in black.
- Alerts: certain filters should be able to cause alerts. For instance, when a certain very rare condition happens, you could be notified with a beep and/or visually.
- More integration with Visual studio: such as, double click would take you to the file/line where the message was logged from.


