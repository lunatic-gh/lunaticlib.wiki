# Using existing option types

There is an API that allows you to create custom Options and Lists for them, similar to vanilla's option lists.
The reason this exists is because in my opinion, Minecraft's Native Options code is a mess, only really being viable if you want to use what already exists, providing no way to create options with a custom design for example.

This aims to fix this issue.

First of all, there are some basic option types that already exist, like a Cycling-Option for Booleans, or Sliders for Doubles or Integers.
These can be created in a very basic way. Here's an Example for an option which has a boolean as a value:
```java
private final BooleanCyclingOption exampleBooleanOption = new BooleanCyclingOption("Test Option", true, val -> System.out.println("VALUE CHANGED TO: " + val));

// Same as above, but with a custom option text. Read below on "Optional Arguments"
private final BooleanCyclingOption exampleBooleanOptionWithCustomValueText = new BooleanCyclingOption("Test Option", val -> val ? "Enabled" : "Disabled", true, val -> System.out.println("VALUE CHANGED TO: " + val));
```

Let's break it apart. It takes 3 arguments:
- Key: This is the left part of the option's button text. The above implementation would show the widget text as `Test Option: On` or `Test Option: Off` respectively.
- Default Value - This is the value that is assigned as default when the option is being created.
- Value Change Callback - This is the action that runs whenever the option value changes due to the player clicking the option's widget. <br>
In this case, it will print `VALUE CHANGED TO: <new-value>` to the Game's Console.

Optional Arguments:
- Value Text - If you dont like the default ("On" or "Off" respectively) you can provide your own. If you want to provide it, it's the second argument.

Now you can use the created option for saving a value. If you want to retrieve/change it later through code, you can use:
```java
public boolean getOptionValue(){
    return yourCustomOption.getValue(); // Returns the option's current value.
}

public void setOptionValue(){
    yourCustomOption.setValue(true); // set the option's value to true
}
```