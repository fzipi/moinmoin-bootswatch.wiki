Install
-------

1. Get the files by cloning the repository or download a zip and unpack it.  
   To clone:

        git clone https://github.com/dossist/moinmoin-memodump.git

2. Copy memodump.py into `wiki/data/plugin/theme/`.

        cd moinmoin-memodump
        cp memodump.py YourMoinDirectory/wiki/data/plugin/theme/
    
3. Copy whole directory `memodump` into `MoinMoin/web/static/htdocs/`.

        cp -a memodump YourMoinDirectory/MoinMoin/web/static/htdocs/
    
4. Copy image files for default *modernized* theme into memodump directory.

        cd YourMoinDirectory/MoinMoin/web/static/htdocs
        cp -a modernized/img memodump/

5. Done!
   If you run MoinMoin in a server, you might have to terminate running MoinMoin processes to reflect changes.  
   e.g. On Ubuntu:
   
        pkill moin


How to use
----------

There are two ways to apply the theme.

### As your personal theme ###

If you want to keep the default theme unchanged, go for this.

* Log into your wiki and go to user preferences page.
  (**Settings** near the upper left corner, then **Preferences**)
* Choose **memodump** from Preferred theme dropdown box.
* Hit *save* button at the bottom of the page.

### As the default theme ###

Edit `wikiconfig.py` to change `theme_default`.
(`wikiconfig.py` will be found in `YourMoinDirectory/wiki/config/`.)

        theme_default = 'memodump'

Please note that indentations are important in python codes, and here you must
indent the line by exactly 4 spaces.
