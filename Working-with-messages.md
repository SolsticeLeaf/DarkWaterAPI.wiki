When the plugin is launched, the "messages" folder from the jar is automatically copied to the plugin folder. If "messages" is missing, then an empty folder is created in the plugin directory. The "messages" folder should contain json files named "Language.json". For example: "en.json" and "ru.json". The folder must be in the resources directory. 

File structure in the end:

```txt
.
└── resources
    └── messages
        ├── en.json
        └── ru.json
```

To work with messages, you need to call getMessages() and getLocales() from DarkWaterAPI in the main class.


```java
public final class TestPlugin extends DarkWaterJavaPlugin { // Main class

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

    private void sendMessageToPlayer(Player player) {
        SendMessages sendMessages = new SendMessagesImpl(this);
        sendMessages.sendMessageWithPrefix(player, Message.MESSAGE_HELLO); // We send to player the message "message_hello" from the json file.
        // This text will correspond to the selected localization of the player.
    }
}
```

When specifying a key (In the case of the example - Message, inherited from Messageskeys) - the key is converted to lowercase.
You can also get text from a file without sending it to the player using the **getMessages()** and **getLocales()** methods in DarkWaterAPI:

```java
public final class TestPlugin extends DarkWaterJavaPlugin {

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

    private void sendMessageToPlayer(Player player) {
        Messages messages = getMessages(); // We receive messages
        PlayerLocale locales = getDarkWaterAPI().getLocales(); // We get the players' localizations (You can use DarkWaterAPI.getInstance() instead of getDarkWaterAPI())
        player.sendMessage(messages.getComponentMessage(locales.getPlayerLocale(player), Message.MESSAGE_HELLO)); // Send a message_hello message from a file according to the player's language
    }

}

```

------------------------------

File "en.json":

```json
{
  "prefix": "message prefix",
  "message_hello": "Hello player!"
}
```

File "ru.json":

```json
{
  "prefix": "message prefix",
  "message_hello": "Привет, игрок!"
}
```

------------------------------

The SendMessages class in some methods supports the replacement of words in the text.
For example, we have in the message files the key "test_message": "Hi, {PLAYER}".
There are two ways to replace "{PLAYER}" in this message:

**First:**

Using the "Replace" enum which was inherited from the ReplaceKeys interface

```java
SendMessages sendMessages = new SendMessagesImpl(plugin);
sendMessages.sendMessageWithPrefix(player, Message.TEST_MESSAGE, Replace.PLAYER, PlayerUtils.getPlayerName(player));
```

------------------------------

**Second:**

Using a regular string

```java
SendMessages sendMessages = new SendMessagesImpl(plugin);
sendMessages.sendMessageWithPrefix(player, Message.TEST_MESSAGE, "{PLAYER}", PlayerUtils.getPlayerName(player));
```

In both cases, the word "{PLAYER}" will be replaced with the player's name.