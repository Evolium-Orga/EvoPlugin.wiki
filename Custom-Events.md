## How to setup EvoPlugin Events

This page will explain to you how you can know when a player gain exp, period upgrade or downgrade etc, basically it's working like other spigot events.

### Detect when player period change

Okay so basically if you want to detect when player period change you can do that in your listener:

```java
package fr.palmus.plugin.listeners;

import fr.palmus.plugin.EvoPlugin;
import fr.palmus.plugin.components.PlayerManager;
import fr.palmus.plugin.listeners.custom.PlayerPeriodChangeEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class Example implements Listener {

    EvoPlugin inst = EvoPlugin.getInstance();
    
    // create the event
    @EventHandler
    public void onPeriodChange(PlayerPeriodChangeEvent e){
        // checking the period action ( UPGRADE, DOWNGRADE or RESET )
        if(e.getAction() == PlayerManager.PeriodAction.UPGRADE){
            e.getPlayer().sendMessage("Your period have been upgrade to " + inst.getComponents().getPeriod(e.getPeriod()));
        }

        if(e.getAction() == PlayerManager.PeriodAction.DOWNGRADE){
            e.getPlayer().sendMessage("Your period have been downgrade to " + inst.getComponents().getPeriod(e.getPeriod()));
        }

        if(e.getAction() == PlayerManager.PeriodAction.RESET){
            e.getPlayer().sendMessage("Your period have been reset");
        }
        
        // you can also access to the PlayerManager instance of the player concerned
        e.getPlayerManager();
    }
}
```


All events work the same, here is the list of events available: ```PlayerExpChangeEvent, PlayerPeriodChangeEvent and PlayerMoneyChangeEvent```