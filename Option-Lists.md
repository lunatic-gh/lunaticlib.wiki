You can also create a list that contains options, and can be scrolled through.

First, you want to create a List. This should usually be done whenever initializing your Screen:
```java
    OptionListWidget list = new OptionListWidget(0, 0, this.width, this.height);
```

It takes the following arguments:
- X
- Y
- Width | NOTE: The Width for the actual Option widgets is automatically calculated to be `width - (left/right margin of 2) - (scrollbar-width of 6)`
- Height

Next, you want to add some options to the list:
```java
    OptionListWidget list = new OptionListWidget(0, 0, this.width, this.height);
    list.addSingleOption(yourOption);
```
NOTE: You don't want to create options here. Doing this would re-create the option everytime the screen is opened (and therefore re-assign the values).

Lastly, you want to add the List to the actual screen-widgets so it gets added and rendered:
```java
    OptionListWidget list = new OptionListWidget(0, 0, this.width, this.height);
    list.addSingleOption(yourOption);
    this.addDrawableChild(list);
```

And done, you will now have a List that (for this example) will look like this:
![image](https://github.com/lunatic-gh/lunaticlib/assets/80840951/1e0642fe-1e9c-45f3-bc48-a5c58252c322)
