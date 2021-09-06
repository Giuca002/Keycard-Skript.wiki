# Options
Everything needed to configure your Skript will be found under Options: ,it starts at line 8 
```
options:
	#Blocks down Dont touch ...3 is default
	down: 3
	actionbar: action
	#if actionbar is set to chat it will display messages in chat if set to action it will be action bar if set to both its both
	#Card Information... ex: {@l1} {@name} <= thats the card layout
	name: ACCESS CARD
	l1: &bL1 
	l2: &6L2 ...ect

```
## **Down**
This is how many block down you want your block to be for the keycard reader to work this should not be touched 
```
	down: 3
```
### **Action**
Action is a option of how error and success messages should be told to the player you can choose from "both" to have both, "chat" to display it in the chat, or "action" to display it in the action bar
```
	actionbar: action
```
## **Name:**
This is the name of the keycard example: this is the name of the keycard the default being "ACCESS CARD" this is shared by all keycards
```
	name: ACCESS CARD
```

## **Level:**
Level defines what doors your keycard can open
```
	l1: &bL1 
	l2: &6L2 
	l3: &cL3 
	l4: &0L4 
	l5: &5L5
	m: &9MASTER
```
## **Error Messages:**
Error messages are reserved when your keycard is not a high enough level.. and can't open the door
```
	# Error Messages ...You cant use varibles in error messages or success messages type it manually :(
	El1: &cYou need a L1 ACCESS CARD or higher.
	El2: &cYou need a L2 ACCESS CARD or higher.
	El3: &cYou need a L3 ACCESS CARD or higher.
	El4: &cYou need a L4 ACCESS CARD or higher.
	El5: &cYou need a L5 ACCESS CARD or higher.
```
## **Success Messages:**
Success Messages are reserved when you have open your door successfully 
```
	# Success Message
	Sl1: &aAccess Granted.
	Sl2: &aAccess Granted.
	Sl3: &aAccess Granted.
	Sl4: &aAccess Granted.
	Sl5: &aAccess Granted.
```
## **Blocks:**
This is the block need for the button to become a keycard reader It will make sense in a bit ...read this page: 
https://github.com/Giuca002/Keycard-Skript/wiki/Door-in-game
```
	#Blocks
	l1block: light blue concrete
	l2block: orange concrete 
	l3block: red concrete
	l4block: black concrete
	l5block: purple concrete
```
## **Buttons:**
This is button you want to use for your keycard reader
```
	#Buttons
	l1button: stone button
	l2button: stone button
	l3button: stone button
	l4button: stone button
	l5button: stone button
```
## **Keycard Item:**
This is the Item you want to use for your keycard to be
```
	#Keycard item block
	l1item: light blue stained glass pane 
	l2item: orange stained glass pane
	l3item: red stained glass pane
	l4item: black stained glass pane
	l5item: purple stained glass pane
	mitem: blue stained glass pane
```

