## Modify Player data

***

In this section I'll show you how you can modify player data

### Adding exp

Let's start with a basic example like how to manage the amount of exp a player has:

```java
package fr.palmus.evoplugin;

import fr.palmus.evoplugin.api.player.EvoPlayer;
import org.bukkit.entity.Player;

public class Example {

    /**
     * Basically all Player Data function are mainly stock in the EvoPlayer class,
     * if you want to get some infos about a player you have to access his EvoPlayer Instance
     * and get any player data you want
     */
    private void manageExp(Player player) {

        EvoPlayer evoPlayer = EvoPlayer.getInstanceOf(player); // Getting the instance of the EvoPlayer

        /**
         * The function are pretty self explanatory
         */
        evoPlayer.addExp(10);
        evoPlayer.addExp(-10); // To subtract the exp of a player you can just pass a negative number

        evoPlayer.setExp(1000);
        evoPlayer.resetExp();
    }
}
```

***

### Manipulate Period

You can also upgrade or downgrade player period with the following code:

```java
package fr.palmus.evoplugin;

import fr.palmus.evoplugin.api.player.EvoPlayer;
import org.bukkit.entity.Player;

public class Example {

    /**
     * Basically all Player Data function are mainly stock in the EvoPlayer class,
     * if you want to get some infos about a player you have to access his EvoPlayer Instance
     * and get any player data you want
     */
    private void managePeriod(Player player) {

        EvoPlayer evoPlayer = EvoPlayer.getInstanceOf(player); // Getting the instance of the EvoPlayer

        /**
         * The function are pretty self explanatory
         */
        evoPlayer.periodUpgrade();
        evoPlayer.periodDowngrade();
    }
}

```