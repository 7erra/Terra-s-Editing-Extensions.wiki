# Debug Console
The new debug console is the largest improvement in this project. It will be displayed on the right of the vanilla one. The different pages are filled with various sections which should make repetetive tasks less complicated.  
  
## Page 1: General
The first page is filled with smaller improvements.  
* **Side Player** - Change your own side to experience the mission in different angles. Changing the side to civillian will stop the enemies shooting at you (as long as you behave yourself that is).
* **Enable Teleport** - Pressing SHIFT and T will teleport yourself to the position under your cursor
* **Show Icons Over Units** - A 3D symbol will tell you where all the units are even through terrain and walls
* **Draw Grids** - This part consists of two options: The first one will enable the background grids in the GUI Editor while the second checkbox will draw the current grid as soon as checked. It is recommended to use the first option for editing GUIs with the vanilla editor to have a fullscreen represantation of the grid.
* **Change GUI Editor Grid** - From top to bottom:
  * DROPDOWN menu: The drop down menu will let you choose from either the GUI_GRID or the UI_GRID. While the GUI_GRID is used by the majority of the game's dialogs, the UI_GRID is the more modern one as it uses pixelGrid instead of safeZone values
  * ORIGIN button: Let's you select a position on the screen where your dialog should originate from when changing UI sizes
  * SET button: After changing a value from the edit boxes below this button will set the changes into effect. Remember to export the new defines with the next button:
  * EXPORT GRID button: Copies the values from the edit boxes to the clipboard. Insert these into your defines or at the top of the dialog.
  * X, Y, W, H edit boxes: Chaning these will change the exported defines. While manual changes are possible you can also use the COMBO and the ORIGIN display to adjust your positions.
  * Variable edit box: When exported this variable will apear with the appendix _X/_Y/_W/_H as in GUI_GRID_X etc. If you don't wish to overwrite the previous defines just change this variable (eg CGUI_GRID for a centered version of the GUI_GRID with X = 0.5 and Y = 0.5)
* **Clear Chat** - Removes all previous messages from the chat to keep it clean, useful when printing results with systemChat command
* **Switch Unit** - Take control over the unit you are looking at
* **Set Time** - Change ingame time to selected one. Sunrise and sunset can be found in the tooltip of the pictures as well as the different symbols in the combo.

## Page 2: More Watch Fields
A better alternative to the default watch lines as they are limited to only four while you can create up to  ~250 extra watch fields.
* Add button: Creates new set of controls
* Checkbox Live: Checking this checkbox will add the entry to the Live Debug and keep you updated while moving around
* The expression in the edit will be evaluated on each frame unless you are editing it to avoid rpt log spam
* Deleting an entry will remove it from the list as well as the Live Debug if opened in it
* When no value is returned the output will display "#NIL" and change it's background to red
* All entries are saved to the profileNamespace for persistency (variable: "TER_3den_watchCommands")

## Page 3: Custom Commands
A place to store you most used functions while giving the option to change the locality of the command. To test you can try the following command, which effect will only be visible on the specified receiver: `systemChat "test";`
* The combo will tell the game to execute the command on one of the following receivers:
  * Local: Only you will experience the effects. This option will print the returned result to the bottom of the page.
  * Global: Affects everyone, server and clients.
  * Server: Either dedicated server or hosted. If it is a hosted server then the hoster will see the effects as well.
  * !Server: Everyone but the server, meaning all clients or, in case of hosted server, all clients minus hoster.
  * Client (ID): After the above options comes a list of all currently connected players. Selecting one player will make the commands only take effect on the client's machine. If the server is hosted then there will be one player with the ID 2, which is also the server's ID.
* Clicking the EXEC button will execute the code from the edit box on the selected instance. Alternatively you can hit ENTER or NUMPAD ENTER to execute it too.
* Deleting an entry will remove it permanently from the list.
* All entries are saved across sessions in the profileNamespace ("TER_3den_ccArray")

## Page 4: Saved Watch Entries, Target Debugging, BIKI Links
A collection of three utilities.
* **Saved Watch Entries** 
  * Pressing CTRL+F while focused on a vanilla watch field will move the entry to the list. 
  * Moving it back there can either be down via the button "MOVE TO WATCH" or by double clicking an entry.
  * The desired watch field can be set in the dropdown menu.
  * Removing an entry works via the button "DELETE ENTRY" or by hitting the DELETE button on your keyboard.
  * "CLEAR LIST" will remove all entries and reset the profileNamespace variable.
* **Target Debugging** - A 3D control will be drawn at the position of nearby units. The expressions to be evaluated can be set by yourself.
  * To enable target debugging you check the checkbox
  * Adding commands is done by typing in a command which contains the _object variable. If there is no _object variable it will automatically appended to the command meaning that instead of typing `damage _object` you can instead add `damage` only. The "+" button moves the entry to the list.
  * To remove an entry select it and hit the "-" button or press DELETE.
* **BIKI Links** - Kind of like the bookmarks from your browser.
  * Adding: Type the command you want to look up (case sensitive!) and press the "+" button. Input also accepts whole URLs in case you want to look something up on another website.
  * Removing: Add the same command/URL again. The special command "#CLEAR" will remove all entries

## Page 5: Unit Live Watch
Keep track of a specific unit and see what it does.
* At the top of the page is a list of available units which can be searched for variable names or object types.
* Selecting an entry will move the camera at the bottom of the page to the unit and follow it.
* If you want to keep the feed open while moving or continueing the mission then check the checkbox at the top right of the live feed.

## Page 6: KK Debug
KK stands for KillzonKid and he is another scripter. He made some useful extenstions like this one. It is a good alternative to the sometimes messy rpt file.
* The output of the console can happen in different colors. Checking and unchecking the check boxes will change the color to the one shown in the box next to them.
* If Log Time is selected the current system time will be logged before the result.
* Log input let's you decide whether you want to also log which expression led to the result.
* Log to file will create a file or write to one to keep results after closing the game.
* BEEP button will make the console emit a sound and move it into view.
* CLEAR button resets the console and deletes all previous entries.
* CLOSE closes the console (DON'T CLOSE IT ANY OTHER WAY AS THE A3 PROCESS WILL TERMINATE TOO)
* LOG will execute the entered command and show the result.