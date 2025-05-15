The datapack uses my chat-based configuration menu API, `z_configmenu.mcbt`, to create the configuration menu. To access the configuration menu, run `/function oldcombat:config`. You'll see something that looks like this:

![Config](https://github.com/user-attachments/assets/b1d8ef61-b57a-4ca6-8eef-19e6fc39e8bf)

This may look like a lot, and it is, but it's actually very simple.

## How to use the configuration menu

### Main things to note

Each setting has a description that you can see by hovering over the name of the setting, for example:

![image](https://github.com/user-attachments/assets/7f85e786-4cf8-4774-b15a-84d6d8b62014)

The hover text shows the description for the setting, the setting's value (only boolean settings), and the location of the setting in the scoreboard, formatted `Objective/ID` where objective is the scoreboard objective that the setting is stored in, and ID is the internal id of the setting.


The configuration menu have 2 main types of settings:

### Boolean Settings

This is the most common setting in the menu and is usually used for toggling certain features. It can also sometimes be used for configuring a part of a setting, but that's less common.

A boolean setting has 2 possible values: True (1) and False (0). The input itself looks like this:

![Boolean Input](https://github.com/user-attachments/assets/ef0e48f6-7352-4d7e-9821-df6a77c49e65)

If the value is set to true, then [True] will appear green, and [False] will appear red. If the value is false, then it is the other way around.

Clicking [True] will set the value of the setting to 1 (True), and clicking [False] will set the value to 0 (False). Pretty simple. The config page will also reopen once you click something as to update the changes on the config screen.

### Numeric Settings

Numeric settings are settings that are unrestricted integers (whole numbers between -2147483648 and 2147483647), and are mostly used for configuring certain settings. There are no numeric settings on the main page, you'll find them in the sub-configurations (see below) of settings. They look like this:

![Numeric Input](https://github.com/user-attachments/assets/db304ba3-d8ad-4ccb-80f1-ddbae2b03fc3)

They are structured like this:
```
Name: Value [-step] [=] [+step]
```
- Name is the name of the setting 
- Value is the current value of the setting
- step is the predetermined step-size of the setting (see below)

Clicking [+step] increases the value by the step-size, [-step] decreases it by the step size, and [=] is different. [=] autofills a command into your chat box that you can change to manually set a number.

### Submenus

Some inputs have a "submenu" associated with them. These submenus contain additional settings associated with the settings. These submenus are accessible via the [...] button that shows on the settings. Not all settings have this button because they don't have submenus. A setting that has a submenu looks like this:

![image](https://github.com/user-attachments/assets/48382933-7b6d-43f6-9652-359c343f483d)

The submenu itself usually looks something like this:

![image](https://github.com/user-attachments/assets/6ed45a80-f91c-42e8-b9c2-c2d6008e4138)


