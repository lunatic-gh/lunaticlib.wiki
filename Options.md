There is an API that allows you to create custom Options and Lists for them, similar to vanilla's option lists.
The reason this exists is because in my opinion, Minecraft's Native Options code is a mess, only really being viable if you want to use what already exists, providing no way to create options with a custom design for example.

This aims to fix this issue.

# Using existing option types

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

# Creating custom Option types

Let's say you need another option type, one that doesnt exist already. That's relatively easy to do.

First, you create a new class that extends the `AbstractOption<T>` class. replace <T> with the type of value that your Option will have. For example for the existing Boolean Cycling Option, it is `AbstractOption<Boolean>`. In this example, we will create a cycling option with String values.

Now, in most cases, you need 3 things:
- A Constructor matching your value-type. IntelliJ (and most other IDE's i assume) will be able to create this for you automatically.
- A list of possible values that the option can contain, and cycle through.
- An Override for the method "createWidget()", that actually creates an appropriate widget for you.

This is a basic example, allowing you to cycle through the String values "String 1", "String 2" and "String 3":
```java
public class StringCyclingOption extends AbstractOption<String> {

    private List<String> possibleValues;

    public StringCyclingOption(String key, List<String> possibleValues, String defaultValue, ValueChangeCallback<String> valueChangeCallback) {
        super(key, val -> val, defaultValue, valueChangeCallback);
        this.possibleValues = new ArrayList<>(possibleValues); // Create a new mutable list. This is required to be able to shift it later.

        // Here we assign the default value.
        if (!this.possibleValues.contains(defaultValue)) {
            this.possibleValues.add(0, defaultValue);
        }
        while (!this.possibleValues.get(0).equals(defaultValue)) {
            Collections.rotate(this.possibleValues, -1);
        }
    }

    // This needs to be changed to return the first value of the list.
    @Override
    public String getValue() {
        return this.possibleValues.get(0);
    }

    // This shifts the list by 1, until the given value is at index 0.
    // If the given value is not in the list, it will add it to the index of 0.
    @Override
    public void setValue(String value) {
        if (!this.possibleValues.contains(value)) {
            this.possibleValues.add(0, value);
        }
        while (!this.possibleValues.get(0).equals(value)) {
            Collections.rotate(this.possibleValues, -1); // Even if it looks wrong, "-1" is right, because we shift to the left, so the next item is shifted back the stack.
        }
        valueChangeCallback.onValueChange(value);
    }

    @Override
    public ClickableWidget createWidget(int x, int y, int width, int height) {
        return new PressableWidget(x, y, width, height, Text.literal(this.getKey()).append(": ").append(getValueText().apply(getValue()))) {
            @Override
            public void onPress() {
                // On press, we want to cycle the list by 1
                Collections.rotate(possibleValues, -1);
                // After that, we run the callback because the value has changed.
                valueChangeCallback.onValueChange(possibleValues.get(0));
            }

            @Override
            protected void appendClickableNarrations(NarrationMessageBuilder builder) {
                // This can be left empty, if you don't care about narration...
            }
        };
    }
}
```

And that is all you need to know. Happy halloween ^-^

# Option Lists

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