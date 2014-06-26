Tips
====

Compilation of misc. knowledge.


Trails and quick links 
----------------------

They are moved into sidebar area, and will be displayed below the site-wide SideBar content if user has something to be shown.


Site logo
---------

If you use the default image logo, it's most likely that your logo will run off the navbar height.
By disabling the logo, MoinMoin will use your site name as a text logo with a link to the FrontPage.
Just comment out `logo_string` in `wikiconfig.py`:

```python
    logo_string = ...
```
↓
```python
#   logo_string = ...
```

I don't like backlinks!
-----------------------

If you use the latest code of MoinMoin (as of June 2014) [from the repository](https://bitbucket.org/thomaswaldmann/moin-1.9), you can disable backlinking behavior in location area by adding a line to `wikiconfig.py`:

```python
    backlink_method = lambda self, req: 'pagelink'
```

This is not specific for this theme, but viable for other themes as well.
Please note that this is not implemented in MoinMoin 1.9.7. Will work only with the latest code pulled directly from the repository (as of June 2014).