## First steps with Evolium Economy API

This page will explain to you how you can get player economy informations from a EvoPlayer
which I explain how to get her [here](https://github.com/Evolium-Orga/EvoPlugin/wiki/Collect-player-data)

there are 2 economy storage module on the API, first one is basically the money the player currently have which he will lost if he die, the second one is the bank where the player can put he's money to secure it

### Access to player money

If you want to get the money of a player you can do that:

```java
package fr.palmus.evoplugin;

import fr.palmus.evoplugin.api.player.EvoPlayer;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class Example extends JavaPlugin {

    private int test(Player player) {
        /*
         * We are accessing to the EvoPlayer instance corresponding to the player: EvoPlayer.getInstanceOf(player)
         * from here you can access to all the function EvoPlayer offer you
         * such as getMoney()
         */
        return EvoPlayer.getInstanceOf(player).getMoney();
        // Since 1.2 the method have changed from EvoPlayer.getInstanceOf(player).getEconomy().getMoney(); to EvoPlayer.getInstanceOf(player).getMoney();
    }
}

```