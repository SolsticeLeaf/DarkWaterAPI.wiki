## Messaging files

When the plugin is launched, the "messages" folder from the jar is automatically copied to the plugin folder.  
If "messages" is missing, then an empty folder is created in the plugin directory. (If you don't want this, you can override the start() method in DarkWaterJavaPlugin, but first look at what it contains.)

The "messages" folder should contain json files named "Language.json". For example: "en.json" and "ru.json". The folder must be in the resources directory. 

File structure in the end:

```txt
.
└── resources
    └── messages
        ├── en.json
        └── ru.json
```

### File "en.json":

```json
{
  "prefix": "&b[&6DarkWaterAPI&b]: ",
  "message_hello": "Hello player!"
}
```

### File "ru.json":

```json
{
  "prefix": "&b[&6DarkWaterAPI&b]: ",
  "message_hello": "Привет, игрок!"
}
```

## Sending messages

To send messages you just need to initialize the MessagesUtils class:

```java
import kiinse.plugins.darkwaterapi.api.DarkWaterJavaPlugin;
import kiinse.plugins.darkwaterapi.api.files.messages.MessagesUtils;
import kiinse.plugins.darkwaterapi.core.files.messages.DarkMessagesUtils;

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
        MessagesUtils messagesUtils = new DarkMessagesUtils(this);
        messagesUtils.sendMessageWithPrefix(player, Message.MESSAGE_HELLO); // We send to player the message "message_hello" from the json file.
        // This text will correspond to the selected localization of the player.
    }
}
```

When specifying a key (In the case of the example - Message, inherited from Messageskeys) - the key is converted to lowercase.  
You can also get text from a file using the **getMessages()** and **getLocales()** methods in DarkWaterAPI:

```java
import kiinse.plugins.darkwaterapi.api.DarkWaterJavaPlugin;
import kiinse.plugins.darkwaterapi.api.files.messages.Messages;
import kiinse.plugins.darkwaterapi.api.files.locale.PlayerLocales;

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
        Messages messages = getMessages();
        // We receive messages

        PlayerLocales locales = getDarkWaterAPI().getPlayerLocales();
        // We get the players localizations

        player.sendMessage(messages.getStringMessageWithPrefix(locales.getLocale(player), Message.MESSAGE_HELLO));
        // Send a message_hello message from a file according to the player's language
    }

}

```

**Important note:** If, for example, you try to send a message with a key that does not exist, no error will occur. It will just send the name of that key.

## Replacement

The MessagesUtils class in some methods supports the replacement of words in the text.
For example, we have in the message files the key "test_message": "Hi, {PLAYER}".
There are two ways to replace "{PLAYER}" in this message:

### First:

Using the "Replace" enum which was inherited from the ReplaceKeys interface

```java
MessagesUtils messagesUtils = new DarkMessagesUtils(this);
messagesUtils.sendMessageWithPrefix(player, Message.TEST_MESSAGE, Replace.PLAYER, DarkPlayerUtils.getPlayerName(player));
```

### Second:

Using a regular string

```java
MessagesUtils messagesUtils = new DarkMessagesUtils(this);
messagesUtils.sendMessageWithPrefix(player, Message.TEST_MESSAGE, "{PLAYER}", DarkPlayerUtils.getPlayerName(player));
```

In both cases, the word "{PLAYER}" will be replaced with the player's name.