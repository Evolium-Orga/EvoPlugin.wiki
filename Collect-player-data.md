## First step with PlayerManager

This page will explain to you how you can get informations about a player when you've imported the API in your project
which I explain how to get import [here](https://github.com/Palmuss/EvoliumRepo/wiki/Starting-with-Evolium-API#access-to-evoplugin)

### Get player exp

Okay so basically if you want to get the exp from a player you can do that:

```java
package fr.palmus.evoplugin;

import fr.palmus.evoplugin.api.player.EvoPlayer;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class Example {

    /**
     * Basically all Player Data function are mainly stock in the EvoPlayer class,
     * if you want to get some infos about a player you have to access his EvoPlayer Instance
     * and get any player data you want
     */
    private int getXp(Player player){
        
        EvoPlayer evoPlayer = EvoPlayer.getInstanceOf(player); // Getting the instance of the EvoPlayer
        
        return evoPlayer.getExp(); // returning player exp
    }
}
```

### Get player period

If you want to get the period from a player it's pretty similar, you just have to change one thing:

```java
package fr.palmus.evoplugin;

import fr.palmus.evoplugin.api.player.EvoPlayer;
import fr.palmus.evoplugin.enumeration.Period;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class Example {

    /**
     * Basically all Player Data function are mainly stock in the EvoPlayer class,
     * if you want to get some infos about a player you have to access his EvoPlayer Instance
     * and get any player data you want
     */
    private Period getPeriod(Player player){

        EvoPlayer evoPlayer = EvoPlayer.getInstanceOf(player); // Getting the instance of the EvoPlayer

        return evoPlayer.getPlayerPeriod(); // returning player exp
    }
}
```

I let you discover the rest of the function by yourself, as i said everything about period,exp and rank are stock in the EvoPlayer class, i left some comments inside it ! You can take a look if you want to better understand how everything's working