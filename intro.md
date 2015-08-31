# LogWizard  - Introduction

Here are a few things to get you started. When you first run the LogWizard setup, you're greeted with this:

![Start](https://github.com/jtorjo/logwizard/blob/master/images/00_firsttime.jpg)

This is a sample log file, so you can get a bit accustomed to LogWizard. You can select different views, look at the filters (in the left), can modify them, etc.

On bottom-left, you can easily toggle on/off all possible four panes. When all panes are shown, you have something like this:

![Four panes](https://github.com/jtorjo/logwizard/blob/master/images/01_four_panes.jpg)

The left pane is the filter pane - this is where you edit/add/remove filters for your current view. Once you're satisfied with the filters in this view, you can simple forget about it - toggle it off by pressing _**'F'**_.

The upper pane is the one you will use most seldom. It specifies the Template for the log, the log source (for now, just files are allowed), and the log syntax. They are all advanced settings, and most of the time you won't need them.
One thing to note: when you want to rename the current view, you need to toggle this pane on (press **_'S'_**). Then, you'll see an edit box below the tabs - write anything to give your view a different name. When you're done, click on the "-S" button on the bottom-left, and that's it - the pane is hidden.

99% of the time, you will want to see either only the current view, or current view + full log. Below, are both:

![Current View + Full Log](https://github.com/jtorjo/logwizard/blob/master/images/02_two_panes.jpg)

When you want to create a new View, just click on the "+" on the right of the tabs. This will create a copy of the existing view (by copying all filters). Thus, you can tweak it to show less or more lines.

If for a view, you have no filters set (lets say you removed all filters), it will show all the log. Then, you can add filters by pressing "+" on the Filters pane. To see the filter syntax, click on "Tips / Hotkeys" link on the bottom.

![Selected Filter](https://github.com/jtorjo/logwizard/blob/master/images/03_selected_filter.jpg)

When the filter matches something, it will show how many lines it mached (see above, the 'Found' column).
All the Filters are ORed - the first filter that matches dictates the color of the line.
If you want to AND several filters - you add a new Filter, and the conditions you want to AND - write them on different lines. Example:

`$msg contains Kaspersky`  
`$msg startswith Process`  
`color green`

Selecting a filter will show all lines that actually match it - in a bit-darker background (see above). You can move to the next/previous line matching that specific filter by using _**F3/Shift-F3**_ hotkeys (search starts at your selected line).

Whenever you want to search something, in your existing filter, or in the full log, press _**Ctrl-F**_. This will open the Search dialog - enter a phrase, press Enter, and it will take you there. To move to the next/previous occurrence, press **_F3/Shift-F3_**. Note that all the lines matching your search will now have a bit-darker background - this will remain in effect until you press **_Escape_**.

![Search](https://github.com/jtorjo/logwizard/blob/master/images/04_search.jpg)

To go to a specific line or time, press Ctr-G. This will open the Go To dialog:

![Go to](https://github.com/jtorjo/logwizard/blob/master/images/05_goto.jpg)

As you'll note, you can also use offsets, that will interpret the line/time based on your selected line, like +50 will move you after 50 lines, -40s will move you before 40 seconds.

You can focus on the current view with no other distractions. In case the Full Log is shown as well, just press **_'L'_** to toggle it off:

![Just the Current View](https://github.com/jtorjo/logwizard/blob/master/images/06_no_fulllog.jpg)

You can easily move to the next/previous views by pressing **_Ctrl-[RightArrow]_** or **_Ctrl-[LeftArrow]_**

You can choose to watch only the Full Log. Press _**'L'**_ again.

![Full Log](https://github.com/jtorjo/logwizard/blob/master/images/07_fulllogonly.jpg)

Notice the "Filter(s)" column - this shows that view(s) match that specific line. This can easily show you, when you're in a certain view, what other views match the lines near by.

By pressing **_'L'_** again, you'll go back to showing both the Current View and the Full Log.
