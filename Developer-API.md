## Maven details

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
    <version>3.18.44</version>
    <scope>provided</scope>
</dependency>
 ```

## Get a PvPlayer
In most cases you will need a PvPlayer instance. The static PvPlayer.get() method should be preferred for compatibility with both the premium and free versions.
```java
PvPManager pvpmanager;
// Check if PvPManager is enabled 
if (Bukkit.getPluginManager().isPluginEnabled("PvPManager"))
    pvpmanager = (PvPManager) Bukkit.getPluginManager().getPlugin("PvPManager");
if (pvpmanager == null)
    return;

Player player = Bukkit.getPlayerExact("ChanceSD");

// You can get a PvPlayer either through the playerHandler or directly with the static get method
PvPlayer pvplayer = PvPlayer.get(player);
PvPlayer pvplayer = pvpmanager.getPlayerHandler().get(player);

// Let's say we want to know if the player has newbie protection or is tagged
if (pvplayer.isNewbie())
    pvplayer.message("You are a newbie!");

if (pvplayer.isInCombat())
    pvplayer.message("You are in combat!");
```

## Check if two players can PvP
```java
PvPlayer combatPlayer = PvPlayer.get(player);
// You can check each individual protection like this
if (combatPlayer.hasRespawnProtection())
    pvplayer.message("You can't be attacked");

// Or ideally, what you probably want is to check if there's any protections at all
// This returns a boolean, true if the two players can attack each other, false otherwise
boolean canAttack = pvpmanager.getPlayerHandler().canAttack(Player attacker, Player defender);

// This returns a CancelResult enum with the reason why the attack was blocked or CancelResult.FAIL if it wasn't
CancelResult result = pvpmanager.getPlayerHandler().tryCancel(Player attacker, Player defender);
if (result == CancelResult.NEWBIE_PROTECTION)
    // The players can't PvP because one of them has newbie protection
```

Additionally, there are events you can listen to, see below for a list.  

## PvPManager Events
There are some PvPManager events you can listen to. You can find a current list [here](https://github.com/NoChanceSD/PvPManager/tree/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events)  
At the time of writing these are the existing events:  
* [PlayerTagEvent](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/PlayerTagEvent.java)
* [PlayerUntagEvent](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/PlayerUntagEvent.java)
* [PlayerCombatLogEvent](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/PlayerCombatLogEvent.java)
* [PlayerTogglePvPEvent](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/PlayerTogglePvPEvent.java)
* [NewbieProtectionEvent] (https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/java/me/NoChance/PvPManager/Events/NewbieProtectionEvent.java)

You can listen to them as you would any other Bukkit event.  
Feel free to suggest more events or improvements to them.

## Combat Log NPCs
The premium version of PvPManager spawns NPCs on combat log instead of killing on logout.  
For the convenience of other plugins that need to check for this, they have a few metadata values.
```java
Player player;
if (player.hasMetadata("NPC"))
    // Easy check if you need to ignore Player NPCs, Citizens also uses this afaik

if (player.hasMetadata("combat_log_npc"))
    // Specific check for PvPManager combat log NPCs
    // If the player is a combat log NPC, you can get the original player's UUID (the one that logged out) like this
    UUID playerUUID = (UUID) player.getMetadata("combat_log_npc").get(0).value();
```

[Pull Requests](https://github.com/ChanceSD/PvPManager/pulls) are always welcome if you have anything you would like added or fixed.  
If you have questions, feel free to ask in discord or in the Spigot/Bukkit thread.