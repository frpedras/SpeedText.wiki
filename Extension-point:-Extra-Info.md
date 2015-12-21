This extension point was created to make possible to add extra information to the items of suggestion List.
Without the extra information:

![](http://i.imgur.com/rTWXeJa.png)

Example of extension that only add info+index to each item:

![](http://i.imgur.com/XndsMEs.png)

To use this extension point you must implement the interface "SpeedTextExtraInfo". It has only one method: public Collection<String> extraInfo(Collection<String> list, File file) It receives the suggestion list and a file (everytime the button "Suggest" is pressed) and expects a list(only with the new info) with the same size and the order of the param list. The file is the class that contains the variables, fields or methods of the suggest list.