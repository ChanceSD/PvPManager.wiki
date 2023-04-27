PvPManager doesn't have many Javadocs but most of the method names are self explanatory.  
When in doubt you can also take a look at the source code and see what a method does.  

Maven Repo:
```xml
<repository>
    <id>CodeMC</id>
    <url>https://repo.codemc.org/repository/maven-public/</url>
</repository>
```
Artifact Information:
```xml
<dependency>
    <groupId>me.NoChance.PvPManager</groupId>
    <artifactId>pvpmanager</artifactId>
    <version>3.12.7</version>
    <scope>provided</scope>
</dependency>
 ```

[Pull Requests](https://github.com/ChanceSD/PvPManager/pulls) are always welcome if you have anything you would like added or fixed.  
If you have questions, feel free to ask in discord or in the Spigot/Bukkit thread.

## Get a PvPManager instance
First, you want to have access to a PvPManager instance:
```java
PvPManager pvpmanager;
// Check if PvPManager is enabled 
if (Bukkit.getPluginManager().isPluginEnabled("PvPManager"))
    pvpmanager = (PvPManager) Bukkit.getPluginManager().getPlugin("PvPManager");

// Once this is done you can get the PlayerHandler class
PlayerHandler playerHandler = pvpmanager.getPlayerHandler();
```

## Get a PvPlayer
Which allows you to get PvPlayer instances for specific players and check for what you need. Example:
```java
Player player = Bukkit.getPlayerExact("ChanceSD");

// You can get a PvPlayer either through the playerHandler or directly with the static get method
PvPlayer pvplayer = PvPlayer.get(player);
PvPlayer pvplayer = playerHandler.get(player);

// Let's say we want to know if he has newbie protection or is tagged
if (pvplayer.isNewbie())
    pvplayer.message("You are a newbie!");

if (pvplayer.isInCombat())
    pvplayer.message("You are in combat!");
```

As you can see, it's very simple. Additionally, there are some events you can use, see below for a list.  
That's pretty much all you need to do if you want to hook into PvPManager.

## PvPManager Events
There are some custom events you can listen to. You can find a list [here](https://github.com/NoChanceSD/PvPManager/tree/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events)  
At the time of writing these are the existing events:  
* [PlayerTagEvent](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/PlayerTagEvent.java)
* [PlayerUntagEvent](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/PlayerUntagEvent.java)
* [PlayerCombatLogEvent](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/PlayerCombatLogEvent.java)
* [PlayerTogglePvPEvent](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/PlayerTogglePvPEvent.java)

They should be self-explanatory, use them as you would any Bukkit event.  
Feel free to suggest more events or improvements to them.