## Create commands

DarkWaterAPI makes it easier to create commands.

```java
import kiinse.plugins.darkwaterapi.api.DarkWaterJavaPlugin;
import kiinse.plugins.darkwaterapi.api.commands.Command;
import kiinse.plugins.darkwaterapi.api.commands.CommandContext;
import kiinse.plugins.darkwaterapi.api.commands.DarkCommand;
import kiinse.plugins.darkwaterapi.api.commands.SubCommand;
import kiinse.plugins.darkwaterapi.api.files.locale.PlayerLocale;
import org.bukkit.command.CommandSender;
import org.jetbrains.annotations.NotNull;

// @Command(command = "test", permission = "test.command.first") - This can also be done if you do not want to do any actions on the command without arguments
public class TestCommands implements DarkCommand {

    public TestCommands(@NotNull DarkWaterJavaPlugin plugin) {
        super(plugin);
    }

    @Override
    @Command(command = "test", permission = "test.command.first")
    public void command(@NotNull CommandContext context) {
        DarkWaterJavaPlugin plugin = getPlugin(); // Getting plugin
        CommandSender sender = context.getSender(); // Getting command sender
        PlayerLocale senderLocale = context.getSenderLocale(); // Getting command sender locale
        String[] args = context.getArgs(); // Getting command args
        // Actions for the /test command
    }

    @SubCommand(command = "2", permission = "test.command.second", parameters = 1, disallowNonPlayer = true)
    public void command2(@NotNull CommandContext context) {
        // Actions on the /test 2 <argument> command, which is only allowed to users (Cannot be executed from the console). The specified argument will be in args[0]
    }
}
```

If the user does not have rights to this command (or there are not enough arguments (or more than allowed)), then a message will be sent to him, taken from messages.json from DarkWaterAPI. Those. no need to catch it all.

## Register commands

It remains only to register this command in the main class.

```java
import kiinse.plugins.darkwaterapi.api.DarkWaterJavaPlugin;
import kiinse.plugins.darkwaterapi.core.commands.CommandManager;

public class TestPlugin extends DarkWaterJavaPlugin {

    @Override
    public void onStart() throws Exception {
        CommandManager commandManager = new CommandManager(this);
        commandManager.registerCommand(new TestCommands());
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }
}
```