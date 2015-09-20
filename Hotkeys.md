# Hotkeys in LogWizard

At this time, the Hotkeys can not be changed. They are as follows

## Navigating witin the current pane:
- **Ctrl-[right-arrow], Ctrl-[left-arrow]** - Move between views (tabs)
- **Home, End, PgUp, PgDown, Up-arrow, Down-arrow** - Move within the current view (tab). These work no matter what control has focus.
- **Ctrl-[up-arrow], Ctrl-[down-arrow]** - scroll up/down


## Navigating within panes:
Tab/Shift-Tab
- navigates within the important panes. There are 3 important panes, not all of them may be visible at a given time:
  * **The Filter Pane** (left-most pane) - you can toggle it on/off
  * **The Views Pane** - this shows all the views for the current log file 
  * **The Full Log Pane** (right-most pane) - From the latter two, at least one needs to be shown


## Searching:
- **Ctrl-F** - Start searching for a text within the current view (tab). Note: once you search for a text, by default, we mark all the lines that contain that text
- **Escape** - Ends the search. All lines that were marked as "containing text", are now unmarked.

## Searching Next/Previous:
- **F3, Shift-F3** - These are context dependent: If there is a Search running (you end a search by pressing Escape), it will continue to search for that text within the current view (tab), by going Next/Prev. If there is no Search running, they will navigate through the selected Filter (in the filter pane), showing exactly the lines that match that specific filter.

  
## Go to Line/Time
- **Ctrl-G** - Allows going to a the closest line or time. Allows for offsets (+/-) to make the distance relative to your selected line, such as +10 (add ten lines), -1:10:05 (before 1h 10mins 5 secs), +7m (add 7 minutes), etc.
  
## Clipboard:
- **Ctrl-C** - Copies current line(s) to clipboard (excluding date/time, level, etc.)
- **Ctrl-Shift-C** - Copies full line(s) to clipboard (including date/time, level, etc.)

Note that you can select several consecutive lines for copying them to clipboard.

## Font:
- **+/-** - Increase/Decrease the current font size

## Bookmarks:
- **Ctrl-F2** - Mark current line as a bookmark
- **Ctrl-Shift-F2** - Clear all existing bookmarks
- **F2, Shift-F2** - Move to next/previous bookmark


Toggle Hotkeys:
F, S, L
- Show/Hide Filters, Show/Hide Source, Show/Hide full Log
  These work ONLY if not on an Edit (text box) control
H
- Toggle History: this allows you to focus directly on the History, and it shows you the 
  full list of log files in the history. You can easily select one and it will load it.
  You can easily toggle back to whatever you were doing by pressing H again.
M
- Toggle showing log-message only 
  If turned on, only the message is shown (no time/date/level/etc)
  If turned off, all message info is shown
  
  
## Miscellaneous
- **Ctrl-N** - New Log Wizard window  
- **Ctrl-O** - Open Existing view in Windows Explorer
- **Ctrl-P** - Open the Preferences Window
- **F5** - Refresh current view
