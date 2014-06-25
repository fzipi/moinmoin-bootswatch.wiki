Editing Menu
============

The dropdown menu consists of links to useful pages and actions.
You can define your own menu in `wikiconfig.py` and override the default one.

Menu is built up from two variables: a list of menu items and a definition dictionary.
The list consists of names, while the dictionary carries detailed information (label, where to link to etc) on each name in the list.


Config Variables
----------------

You can customize the menu via following variables in `wikiconfig.py`.

* `memodump_menuoverride`  
    A list of strings which defines menu itself.  
    It will **override**, not be appended to, the default menu list.

* `memodump_menu_def`  
    An optional dictionary of menu item definitions. Define this when you need detailed definitions of
    menu entries, otherwise they are automatically generated. (described later)  
    It will be appended to the default dictionary and will overwrite any overlapping keys.


memodump_menuoverride
---------------------

Menu items are assembled in the order they defined in this list.
Details will be pulled (if any) from the definition dictionary, otherwise are automatically generated according to how item names are written.

Example:

```python
    memodump_menuoverride = {
        '----',       # horizontal rule
        '===== Display =====', # menu header
        'raw',                 # action name
        'print',               # action name
        '----',
        '===== Navi =====',
        'RecentChanges',       # not action name, but defined in menu_def
        '----',                # auto-removed if no entry below
        '===== Edit =====',    # same as above
        'RenamePage',          # action only available for users with permission,
        'DeletePage',          # and auto-removed if unavailable
    }
```

Names in this list are interpreted in several ways.

* **An action name, e.g. `'raw'`**  
  Will turn into a link to the given action.
* **Header title, e.g. `'== Header =='`**  
  Decorate the name in the way we do for headers in wiki syntax.
* **Separator, e.g. `'----'`**  
  Again, just write what we do for rules in wiki syntax.  
  `'__separator__'` will also be accepted as a rule.
* **A name defined in the dictionary**  
  Will pull information from the dictionary rather than automatically generate it.  
  Label string, link destination, query string and contextual removal can be controlled.

Headers and separators are automatically culled if they have no entries between them.  
Details on action name and defined name are below.


### Action names ###

MoinMoin has additional functions called *action* which does various works besides normal page view such as editing pages, searches and setting user preferences. These can be accessed via query string in URL (e.g. `http://site/page?action=something`).

You can simply add a name of an action to the list, and it will automatically turn into a link to the current page with given action if:

* No entry was found in the dictionary
* Or there was an entry for the name and there still was no information about link destination (`'href'` and `'args'`) in the entry (giving `'title'` only will work)

Please note that if given action is not allowed, the item will be ignored.


### Names defined in the dictionary ###

> Define details in the dictionary to turn menu items into links to various pages.

A list item will turn into a link to a page if:

* You had an entry for a list item in the dictionary
* And the entry contained information on `'href'` and/or `'args'`

If `'href'` is omitted and only `'args'` is set, `'href'` will automatically be set to the address of the current page.
Detailed description about dictionary will be found below.


memodump_menu_def
-----------------

This dictionary will be merged into default dictionary, then names in the list `memodump_menuoverride` will be looked up on it to see if there is some data. If there is some, it will be used. If not, it will be automatically generated.

Example:

```python
    memodump_menu_def = {
        'raw': {
            'title': u'Source Text',
            'href': '',
            'args': {},
            'special': False,
        }
    }
```