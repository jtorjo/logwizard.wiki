# LogWizard - Toggles

I developed LogWizard to show you as much information as possible - at any time, you can choose to remove any clutter information you don't care about. There are four panes in LogWizard:

- **Left Pane** - This, by default, is the Filter Pane. It contains all the Filters in the Current View. It enables editing filters and to easily enable/disable them.
- **Source Pane (Top Pane)** - This contains information about the Log Source - the file name, its line syntax, and what template to apply (the template contains all the Views that are shown). These are all advanced topics - and you'll very seldom need them. One thing to note is when you want to change the name of the current View. You will toggle this Pane ON, and you will notice below the tabs, the label "View" and a text box with the name of the current View - just type in there whatever you want to change the View to. Then, toggle the Pane OFF.
- **Current View Pane (Middle Pane)** - This contains the current View.
- **Full Log Pane (Right Pane)** - This contains all lines in the Log. As an added bonus, you'll see the "View(s)" column - which for each line, shows what Views match it. It can be very useful when you find a culprit line and you want to see what happened before and after it.

You will usually want to see at most two panes: The Current View Pane and/or The Full Log Pane. Say Hi to **Toggling Hotkeys**:

- `Alt-F` - Toggle Filter Pane ON/OFF
- `Alt-O` - Toggle s[O]urce Pane ON/OFF
- `Alt-L` - Toggle Current View Pane/Full Log Pane (rotate between CV-only <-> CV/FL <-> FL-only)
- `Alt-T` - Toggle Title ON/OFF. If you toggle this OFF, I remove the title + border + the lower pane where Toggles, History and a few other buttons are shown.

But LogWizard is way more powerful than just the above:
- To easily remember - All Toggle Hotkeys are `Alt-[letter]` hotkeys
- You can access all Toggles with the "Toggles" button on the bottom-left
- If the title is toggled off (thus, the "Toggles" button is not visible), you can right-click on the "Bug" icon (on top-right), and you get access to the Toggles again
- The "Toggles" menu reminds you about the hotkeys, by showing the hotkey letter in `[]` brackets. For instance, we show you `[S]tatus`, to hint that you can also use `Alt-S` for the same effect

I've created these toggles to give you the most flexibility - to maximize your view space - you just look at what's important to you, without any other overhead.

Here are all the toggles:
- **Current View** - Toggle Current View Pane on/off. Note that at least one of the Current View/Full Log panes will always be visible.
- **Full Log** - Toggle Full Log Pane on/off. Note that at least one of the Current View/Full Log panes will always be visible.
- **Table Header** - toggles the Header (which shows the columns) on/off
- **View Tabs** - toggles showing the Tabs on/off. You can of course toggle them off to save some space. If you toggle them off, the name of the current view is shown in the Header (in the Message column).
- **Title** - toggles the Title + lower buttons + history on/off (again, to save space)
- **Status** - toggles the Status information on/off. Usually you see here information about the current log, when it's loading, filters, searches. If there's an error, and you have it toggled off, it will toggle itself back on temporarily - so you can read the error.
- **Filter Pane** - 
- **Notes Pane**
- **Source Pane**
- **Topmost**
- **Details**


