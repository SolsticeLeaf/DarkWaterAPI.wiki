## Create commands

DarkWaterAPI makes it easier to create commands.

```java
public class TestCommands implements CommandClass {

    @Override
    @Command(command = "/test 1", permission = "test.command.first")
    public void mainCommand(CommandSender sender, String[] args) {
        // Actions for the /test 1 command
    }

    @Command(command = "/test 2", permission = "test.command.second", parameters = 1, disallowNonPlayer = true)
    public void enable(CommandSender sender, String[] args) {
        // Actions on the /test 2 <argument> command, which is only allowed to users (Cannot be executed from the console). The specified argument will be in args[0]
    }
}
```

If the user does not have rights to this command (or there are not enough arguments (or more than allowed)), then a message will be sent to him, taken from messages.json from DarkWaterAPI. Those. no need to catch it all.

## Register commands

It remains only to register this command in the main class.

```java
public final class TestPlugin extends DarkWaterJavaPlugin {

    @Override
    public void onStart() throws Exception {
        CommandManager commandManager = new CommandManager(this);
        commandManager.registerCommands(new TestCommands());
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

}

```