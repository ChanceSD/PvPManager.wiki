Currently, PvPManager doesn't have Javadocs but most of the methods are self explanatory.  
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
    <artifactId>PvPManager</artifactId>
    <version>3.9.4</version>
    <scope>provided</scope>
</dependency>
 ```

[Pull Requests](https://github.com/NoChanceSD/PvPManager/pulls) are always welcome if you have anything you would like added or fixed.  
If you have questions, feel free to ask in discord or in the Spigot/Bukkit thread.

## Get a PvPManager instance
First, you want to have access to a PvPManager instance:
```java
PvPManager pvpmanager;
// Check if PvPManager is enabled 
if (Bukkit.getPluginManager().isPluginEnabled("PvPManager"))
    pvpmanager = (PvPManager) Bukkit.getPluginManager().getPlugin("PvPManager");
// Alternatively, you can use this but the method above is preferred.
if (Bukkit.getPluginManager().isPluginEnabled("PvPManager"))
    pvpmanager = PvPManager.getInstance();
```

Once this is done you can get the PlayerHandler class
```java
PlayerHandler playerHandler = pvpmanager.getPlayerHandler();
```

> ### Important
> If you want to be compatible with both the premium and the free version you can't use the PlayerHandler class since it is obfuscated.
> See below for how to get a PvPlayer without using the PlayerHandler.  
> Currently, you should only use the PvPManager, PvPlayer and the event classes if you wish to support both versions.  

## Get a PvPlayer
Which allows you to get PvPlayer instances for specific players and check for what you need. Example:
```java
Player p = Bukkit.getPlayerExact("NoChanceSD"); //just for the example
PvPlayer pvplayer = playerHandler.get(p);
```
Let's say we want to know if he has newbie protection or is tagged
```java
if (pvplayer.isNewbie())
    pvplayer.message("You are a newbie!");
```
```java
if (pvplayer.isInCombat())
    pvplayer.message("You are in combat!");
```

> ### Important
> If you want to be compatible with both the premium and the free version you can't use the PlayerHandler class to get a PvPlayer since it is obfuscated.
> Instead, you would use the static get() method in PvPlayer, like this:
> ```java
> Player p = Bukkit.getPlayerExact("NoChanceSD"); // just for the example
> PvPlayer pvplayer = PvPlayer.get(p); // You can skip getting the PvPManager and PlayerHandler instances
> ```

As you can see, it's very simple to use. Additionally, there are a few useful utilities you might want in the [CombatUtils class](https://github.com/NoChanceSD/PvPManager/blob/master/PvPManager/src/main/java/me/NoChance/PvPManager/Utils/CombatUtils.java)
That's pretty much all you need to do if you want to hook into PvPManager.

## PvPManager Events
There are some custom events you can listen to. You can find them [here](https://github.com/NoChanceSD/PvPManager/tree/master/PvPManager/src/main/java/me/NoChance/PvPManager/Events)  
As of the time of writing these are the existing events:  
* [PlayerTagEvent](https://github.com/ChanceSD/PvPManager/blob/master/PvPManager/src/main/java/me/NoChance/PvPManager/Events/PlayerTagEvent.java)
* [PlayerUntagEvent](https://github.com/ChanceSD/PvPManager/blob/master/PvPManager/src/main/java/me/NoChance/PvPManager/Events/PlayerUntagEvent.java)
* [PlayerCombatLogEvent](https://github.com/ChanceSD/PvPManager/blob/master/PvPManager/src/main/java/me/NoChance/PvPManager/Events/PlayerCombatLogEvent.java)
* [PlayerTogglePvPEvent](https://github.com/ChanceSD/PvPManager/blob/master/PvPManager/src/main/java/me/NoChance/PvPManager/Events/PlayerTogglePvPEvent.java)

They should be self-explanatory, use them as you would any Bukkit event.  
Feel free to suggest more events or improvements to them.