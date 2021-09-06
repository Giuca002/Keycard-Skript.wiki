# Making Keycards

## 1.  **First your going to want to make a another Level lets just say we are making a level 6 keycard so**
```
	l1: &bL1 
	l2: &6L2 
	l3: &cL3 
	l4: &0L4 
	l5: &5L5
	**l6: &9L6**
	m: &9MASTER
```

## 2. **Now make a error message and success **
```
	El6: &cYou need a L6 ACCESS CARD or higher.
```
```
	Sl6: &aAccess Granted.
```
## 3. **And now a button and block WARNING the block can not be the same as a another one**
```
	l6block: stone
```
```
	l6button: stone button
```
## 4. **And also the keycard item**
```
	l6item: purple stained glass pane
```
## 5. **Ok lets add a Rightclick function MAKE SURE TO BIND YOUR VARIBLES TO IT THATS FOUND IN THE OPTIONS ,also make sure it can open lower level doors just add a or to the** 
```
{@l6} to the if name of player's held item is "{@l6} {@name}" or "{@m} {@name}": 
 on rightclick on {@l6button}:
```
So its should be...
```
	if block at location {@down} meters below the event-block is purple concrete:
		if name of player's held item is "{@l6} {@name}" or "{@m} {@name}":
			if "{@actionbar}" is "chat": 
				send "{@Sl6}" to player
			if "{@actionbar}" is "action": 
				send action bar "{@Sl6}" to player
			if "{@actionbar}" is "both": 
				send "{@Sl6}" to player
				send action bar "{@Sl6}" to player
				wait 1 second
		else:
			cancel event
			if "{@actionbar}" is "chat": 
				send "{@El6}" to player
			if "{@actionbar}" is "action": 
				send action bar "{@El6}" to player
			if "{@actionbar}" is "both": 
				send "{@El6}" to player
				send action bar "{@El6}" to player
				wait 1 second
```
6. **And now add it to the no place**
```
on place:
	if name of player's held item is "{@l1} {@name}" or "{@l2} {@name}" or "{@l3} {@name}" or "{@l4} {@name}" or "{@l5} {@name}" or "{@m} {@name}" or {@l6} {@name}:
		cancel event
```
7. **And last but not least add it to the keychain**
```
		give player 1 {@l6item} named "{@l6} {@name}"
```