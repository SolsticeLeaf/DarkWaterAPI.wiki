DarkWaterAPI provides tools for creating GUIs.
To do this, you need to create a class that inherits from GUI.

First, let's create some object that will be located in the GUI.

```java
public class ExitItem implements GuiItem {

    private final int slot;

    public ExitItem(int slot) {
        this slot = slot; // Slot where the item will be
    }

    @Override
    public int slot() {
        return slot; //Return the slot where the item will be
    }

    @Override
    public ItemStack itemStack() {
        return new ItemStack(Material.BARRIER); // Return the item type
    }

    @Override
    public String name() {
        return "Exit"; //Return the name of the item
    }

    @Override
    public GuiAction action() {
        return new GuiAction() {
            @Override
            public void click(Player player) {
                // Running code
            }
        }; // Return the action when the item is clicked
    }
}
```

Now let's create the class itself

```java
public class TestGUI extends GUI {

    public TestGUI(int size, String name) {
        super(size, name);
        setItem(new ExitItem(0); //Place our item in the first cell
        setItem(new ExitItem(size-2); //Place our item in the penultimate cell
        setItem(new ExitItem(size-1); //Place our item in the last cell
    }
}

```

It remains only to call it during some action (For example, in a command):

```java
new TestGUI(27, messages.getStringMessage(player, Message.TESTGUI_NAME)).open(player);
```

All is ready. A GUI of 27 slots will be opened with the name under the key "testgui_name" in the message files, in which the first slot and the last two will contain our subject