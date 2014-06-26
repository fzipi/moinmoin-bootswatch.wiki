UI Translation
==============

If your default language is not `en`, some UI strings will be left untranslated, resulting in weird look. To get them translated, consider making [WikiDictionary](http://moinmo.in/HelpOnDictionaries) pages on your wiki.


WikiDictionary
--------------

You can have translation table in wiki pages named in special ways.
By default, these pages are named like `JapaneseDict`, where `Japanese` indicates language.
For other languages, page names will be `GermanDict`, `FrenchDict` and so on.


Sample
------

For example, here is my `JapaneseDict` page.

```
#format wiki

=== memodump UI (this line is ignored) ===
 Navigation:: ナビゲーション
 Menu:: メニュー
 Edit SideBar:: サイドバー編集
 Trail:: 最近見た5件
 Help:: ヘルプ
 Administration:: 管理
 Sidebar:: サイドバー
```

* Entries must be styled as [definition lists](http://moinmo.in/HelpOnLists#Definition_Lists), and they must be on the first-level.  
  Leading space and space after `::` is mandatory.
* Everything else will be ignored.
