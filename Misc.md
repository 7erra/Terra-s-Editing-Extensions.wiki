# Misc
A list of other improvements which don't fall under Debug Console or 3den.
* **Functions** - These functions are only meant to be used during editing. Using them in a mission file will make the mod mandatory.
* TER_fnc_controlInfo
```
/*
	Author: Terra

	Description:
	Execute the script and wait for the message "IDC finder initialized on displays:
	[display array]". Then you can hover above any button and see the IDC of the control.
	The tooltip might not be accurate everytime because of control groups. Systemchat
	 output is more reliable.

	Parameters:
	0 - Delay between execution of the function and activation (NUMBER)
		Default: 5
	1 - exclude displays. (ARRAY OF IDDs)
		Default: Standard displays 0, 46 (Game display), 12 (Map), 49 (Escape menu)
	2 - Display IDD for specific display (NUMBER)
		Default: -1

	Example: [] spawn TER_fnc_controlInfo;
*/
```
* TER_fnc_convertNumber
```
/*
	Author: 
	 7erra <https://forums.bohemia.net/profile/1139559-7erra/>

	Description:
	 Converts a given number from a given base to the desired base

	Parameter(s):
	 0: "STRING" - Number to convert
	 1: "STRING" or NUMBER - Current number's base
	 2: "STRING" or NUMBER - New base
	 Possible bases: 2 ("binary"), 10 ("decimal"), 16 ("hexadecimal")

	Returns:
	 STRING - Number with new base

	Example: 
	 ["15",10,16] call TER_fnc_convertNumber; // result: 0x0F
*/
```