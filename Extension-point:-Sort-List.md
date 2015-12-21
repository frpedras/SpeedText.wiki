This extension point was created so another plugin can interact with Speedtext and sort the suggestion list so it can be more friendly user according to the order needed.

For example, lets imagine this sugestion list with 3 variables:

![](http://i.imgur.com/yKfmlxv.png)


It may be more friendly user to you if it was in alphabetical order, like this: 

![](http://i.imgur.com/ZDPNcdm.png)



To use this extension point you must implement the interface "SpeedTextSortList".
It has only one method: public Collection<String> sortList(Collection<String> list)
It receives the suggestion list (everytime the button "Suggestion" is pressed) and expects a list with the same content but in different order.