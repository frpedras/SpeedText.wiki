This extension point was created to make possible to add extra information to the items of suggestion List.
Without the extra information:

![](http://i.imgur.com/rTWXeJa.png)

Example of extension that only add info+index to each item:

![](http://i.imgur.com/XndsMEs.png)

To use this extension point you must implement the interface "SpeedTextExtraInfo". 
It has 2 methods:

* _public String extraInfo(String s, File file)_: It receives a String with the name of a method/variable and the File where the method/variable can be found. It expects to get a String with extra info to add to the suggestion list column.

* _public String getName()_: It returns the name that appears on the combo list to select wich extra info the user wants or no extra info at all.