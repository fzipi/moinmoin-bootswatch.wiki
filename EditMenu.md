Editing Menu
============

The dropdown menu consists of links to useful pages and actions.
You can define your own menu in `wikiconfig.py` and override the default one.

Menu is built up from two variables: a list of menu items and a definition dictionary.
The list consists of item names, while the dictionary carries detailed information (label, where to link to etc) on each name in the list.


Config Variables
----------------

You can customize the menu via following variables in `wikiconfig.py`.

* `memodump_menuoverride`  
    A list of strings which defines menu itself.  
    It will **override**, not be appended to, the default menu list.

* `memodump_menu_def`  
    An optional dictionary of menu item definitions. Define this when you need detailed definitions of
    menu entries, otherwise they are automatically generated (see below).  
    It will be appended to the default dictionary (or will overwrite overlapping keys).


memodump_menuoverride
---------------------

Menu items are assembled in the order of this list.
Details will be pulled (if any) from the definition dictionary, otherwise details are automatically generated according to how item names are written.

Example:

```python
    memodump_menuoverride = {
        '__separator__',       # horizontal rule
        '===== Display =====', # menu header
        'raw',                 # action name
        'print',               # action name
        '__separator__',
        '===== Navi =====',
        'RecentChanges',       # not action name, but defined in menu_def
        '__separator__',
        '===== Edit =====',
        'RenamePage',          # action only available for ones with permission to edit
        'DeletePage',          # same as above
    }
```

Names in this list are interpreted in several ways.


### Action names ###

> In short, simply add an action name to the list and it will turn into a link to the given action.

MoinMoin has additional functions called *action* which does various works besides normal page view such as editing pages, searches and setting user preferences. These can be accessed via query string in URL (e.g. `http://site/page?action=something`).

You can simply add a name of an action to the list, and it will automatically turn into a link to the given action if:

* No entry was found in the dictionary
* Or there was an entry for the name and there still was no information about link anchors (`'href'` and `'args'`) in the entry (giving `'title'` only will work)

Please note that if given action is not allowed, the entry will be ignored.


### Other links ###

> Define details in the dictionary to turn menu items into links to various pages.

A list item will turn into a link to a page if:

* You had an entry for a list item in the dictionary
* And the entry contained information on `'href'` and/or `'args'`

If `'href'` is omitted and only `'args'` is set, `'href'` will automatically be set to the address of the current page.


memodump_menu_def
-----------------


Examples
--------