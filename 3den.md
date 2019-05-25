# 3den
Here is a list of all the improvements that the mod provides to the 3den Editor:
## Tools
Can be found in the top bar of 3den >> Tools >> 7'3 Editing
* **Structured Text Editor**
  * Entering text in the top edit box will display a formatted preview in the bottom edit box.
  * All changes happen as you write.
  * To the right is a list of supported formatting options. More information can be found on the [BIKI about structured text](https://community.bistudio.com/wiki/Structured_Text). There is also a link at the bottom of the GUI to take you there directly from ingame.
  * You can add the formatting option by either selecting an entry and clicking the ADD button or simply double click an item from the list.
  * The FONT LIST button opens a new dialog with a preview of available fonts used in ArmA3.
  * The COLOR PICKER supports formatting as used in the color attribute of structured text.
* **Color Picker**
  * A simple color picker where you can change the slider positions to get different colors. The outputs are in the format ARGB array, procedural texture, config and HTML.
* **Font Picker**
  * View a list of all available fonts.
  * When changing the selection the new font will be displayed in the example text to the right.
  * While having an entry selected you can press CTRL+C to copy the font name.
  * Fonts can be used in the structured text with <t font='fontname'>.
* **attachTo Finder**
  * When attaching objects to one another via the attachTo command it can be a hassle to find the correct offset and orientation. This tool will take care of that.
  * Once opened you can set the currently selected 3den object as the base object.
  * Now select another object and click "SET AS ATTACHED OBJECT" to get the offset and orientation.
  * You can change the base object and attached object at any time. Changes will be handled immediatly.
  * The offset and orientation (used in setVectorDirAndUp) will be displayed in real time.
  * The attachTo command also supports attaching things to so called "memory points". Eg a human model has the memory points spine, arm, hand, etc. All memory points will be shown when checking "Memory Points" checkbox. To only view a specific memory point you can select an entry from the list. The memory point(s) will be drawn as a red square at the position where it is located and where the object will be attached to.
  * Export Commands copies the resulting code to the clipboard. Example output:  
`this attachTo [B_APC_Wheeled_01_cannon_F,[-0.003,0.752,0.688]];`  
`this setVectorDirAndUp [[0,1,0],[0,0,1]];`
  * When one of the objects has a variable name then this will be used. Otherwise _this_
 refers to the attached object and the base object will be represented by its class name.
  * Even after closing the attachTo finder the base object and attached object will be remembered during the session. This means that you can reopen it and the objects will still be set.
* **Key Codes**
  * When working with the onKeyDown eventhandler to detect a key stroke you will have to determine which key was pressed. This is done via the DIK code. [More information on the BIKI](https://community.bistudio.com/wiki/DIK_KeyCodes).
  * As soon as a key is pressed the list will get updated with the corresponding values which are DIK Code as an integer, the hexadecimal value of this integer and the DIK define from "\a3\ui_f\hpp\definedikcodes.inc".
  * When an already pressed key is pressed again the entry of this key is selected.
  * The only key that can't be pressed is the ESCAPE key because it closes the dialog...
  * All entries can be removed by hitting the CLEAR button.
  * There is also a link at the bottom of the GUI which takes you to the BIKI page where DIK codes are explained.
* **Control Types**
  * When creating GUIs it is important to know about the different control types as they behave differently. [These control types are also explained in the BIKI](https://community.bistudio.com/wiki/Dialog_Control#CONTROL_TYPES).
  * Each page showcases one control type with an example, an explanation, a list of event handlers and commands with links to their BIKI pages, and a list of where they are used ingame.
  * All interactable controls have their event handler added to them. When interacting with an example control the result of this eventhandler will be printed to the edit box at the bottom.
  * Some controls can't be drawn in this dialog. In this case refer to the BIKI documenation.

## Context Menu
* **Find Object Type on Map** - Highlights all objects on the map with the same class name with a red icon. Useful for when you want to find a specific building like a super market on the map.
* **Show Building Positions** - When having an object of the house type selected this option will show an icon on the position of these building positions. Those can be used for unit and object placement.
* **Export Marker As String** - The function BIS_fnc_stringToMaker can create a marker in one go instead of having to set all attributes after one another. When having a marker selected in 3den you can export it in the format which this functions uses.
* **Clear Inventory** - Strip a unit naked to start from scratch and apply your own loadout.