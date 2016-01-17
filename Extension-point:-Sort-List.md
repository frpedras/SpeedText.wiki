This extension point was created so another plugin can interact with Speedtext and sort the suggestion list so it can be more friendly user according to the order needed.

For example, lets imagine this sugestion list:

![](http://i.imgur.com/EEcs3RE.png)


It may be more friendly user to you if it was in ascending order by the size of strings, like this: 

![](http://i.imgur.com/ZuM12h8.png)



To use this extension point you must implement the interface "SpeedTextSortList".

It has two methods: 

* _public boolean compare(String a, String b)_
It receives two strings, If String a must appear before String b in the suggestion list, then it must return true.

* _public String getName()_
It returns the name that appears on the combo list to select wich sort the user wants or no sort at all.

        ![](http://i.imgur.com/yPOkEBF.png)