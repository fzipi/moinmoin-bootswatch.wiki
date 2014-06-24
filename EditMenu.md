Editing Menu
============

The dropdown menu at upper right side of the screen is editable.
You can define your own menu in `wikiconfig.py` and override the default one.


Config Variables
----------------

You can customize the menu via following keys in `wikiconfig.py`.

* `memodump_menuoverride`  
    A list which defines what to show in menu.
    It will **override**, not be appended to, the default menu list.

* `memodump_menu_def`  
    A dictionary of menu item definitions. Define this when you need detailed definitions of
    menu entries.  
    It will be appended to the default dictionary (or will overwrite overlapping keys).


memodump_menuoverride
---------------------


memodump_menu_def
-----------------


Examples
--------