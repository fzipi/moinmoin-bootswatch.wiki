SideBar
=======

Create a page named `SideBar` to create your own site-wide sidebar.
In sidebar, list items receive special menu-like styles.  

Sample:
```
{{attachment:prettylogo.jpg}}
 * [[FrontPage]]
 * [[Project1]]
   * [[Project1/Topic1]]
   * [[Project1/Topic2]]
 * [[Project2]]

==== Utility ====
 * <<Action(edit,Edit Sidebar)>>
```


Per-page sidebar
----------------

    #pragma sidebar InsertYourSideBarName

Add this line at the top of the page which you want your customized sidebar on (change Inert... to your per-page sidebar name).

You can include original site-wide sidebar in the per-page sidebar:

    <<Include(SideBar)>>
