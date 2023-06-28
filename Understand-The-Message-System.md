## How to use the EvoPlugin's message system ?

This page will explain to you how you can use the integrated message system.

### Send a message to a player

Okay so basically if you want to send a basic message to a player when he execute a command you can do that:

```java
package fr.palmus.evoplugin;

import fr.palmus.evoplugin.api.messages.Message;
import fr.palmus.evoplugin.api.messages.PrefixLevel;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

public class Example implements CommandExecutor {

    @Override
    public boolean onCommand(@NotNull CommandSender sender, @NotNull Command command, @NotNull String label, @NotNull String[] args) {

        if (!(sender instanceof Player pl)) {
            return true;
        }

        /**
         * Accessing the Message class and sending a message to the player, with a normal Level, the level control
         * different prefix state that can be configured in the EvoPlugin Config !
         */
        Message.sendPlayerMessage(pl, PrefixLevel.NORMAL, "You've just executed the example command !");

        return false;
    }
}
```

As i said in the comments above the PrefixLevel control different prefix state that can be configured in the EvoPlugin Config, this function automatically format your messages and replace placeholder thanks to PlaceholderAPI !


Here is the list of available PrefixLevel: ```PrefixLevel.NORMAL, PrefixLevel.GOOD and PrefixLevel.ERROR```

This function alson contained 2 usefull Messages that you may need in your plugin that are a "no permission" message and an "unknown player" message, to use them it's very easy ( more can be added in future update ):

```java
package fr.palmus.evoplugin;

import fr.palmus.evoplugin.api.messages.Message;
import fr.palmus.evoplugin.api.messages.PrefixLevel;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

public class Example implements CommandExecutor {

    @Override
    public boolean onCommand(@NotNull CommandSender sender, @NotNull Command command, @NotNull String label, @NotNull String[] args) {

        if (!(sender instanceof Player pl)) {
            return true;
        }

        if(!pl.isOnline()) {
            Message.sendPlayerMessage(pl, PrefixLevel.ERROR, Message.UNKNOWN_PLAYER);
        }

        if(!pl.hasPermission("example.use")) {
            Message.sendPlayerMessage(pl, PrefixLevel.ERROR, Message.NO_PERMISSION);
        }

        Message.sendPlayerMessage(pl, PrefixLevel.GOOD, "You've just executed the example command !");

        return false;
    }
}
```

The point of this class is to completely replace the sendMessage() function provided by Bukkit