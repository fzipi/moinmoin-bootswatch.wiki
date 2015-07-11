Misc. Customization
===================


Location area
-------------

On top of page contents, we have an area which shows where in the wiki you are now, and when it was updated last time.  
However, showing the info on every page feels a bit redundant.
You can define a list of pages which comes without the info.  
Define a list `bootswatch_hidelocation` in `wikiconfig.py`. The list has page names as its entries.  
Example:

        bootswatch_hidelocation = [page_front_page, u'SideBar', ]

By default, `page_front_page` is the only page in the list.
