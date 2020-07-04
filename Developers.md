Currently, PvPManager doesn't have a Javadoc page but you can easily access several methods that should allow you to do what you need.  
When in doubt you can also take a look at the source code and see what a method does.  

[Pull Requests](https://github.com/NoChanceSD/PvPManager/pulls) are always welcome if you have anything you would like added or fixed.  
If you have questions, feel free to ask in discord or in the Spigot/Bukkit thread.

## Get a PvPManager instance
First, you want to have access to a PvPManager instance:
```java
PvPManager pvpmanager = (PvPManager) Bukkit.getPluginManager().getPlugin("PvPManager");
```

Alternatively, you can use this but the method above is preferred.
```java
PvPManager pvpmanager = PvPManager.getInstance();
```

Then make the proper checks like if "pvpmanager" isn't null. Once this is done you can get the PlayerHandler class
```java
PlayerHandler playerHandler = pvpmanager.getPlayerHandler();
```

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
As of the time of writing there are 2 events:  
* [PlayerTagEvent](https://github.com/NoChanceSD/PvPManager/blob/master/PvPManager/src/main/java/me/NoChance/PvPManager/Events/PlayerTagEvent.java)
* [PlayerUntagEvent](https://github.com/NoChanceSD/PvPManager/blob/master/PvPManager/src/main/java/me/NoChance/PvPManager/Events/PlayerUntagEvent.java)

Both of them are heavily commented and should be self-explanatory, use them as you would any Bukkit event.

### Some parts of the section below are outdated, ignore for now
The first one is the method isPvP(EntityDamageByEntityEvent event), you can easily check if the event is a fight between two players or something else. Here is a regular listener

```java
@EventHandler
public void onPlayerDamage(EntityDamageByEntityEvent event) {
// With this method everything not considered PvP will be ignored and you can assume that the damager is either a 
// Player or a Projectile and the attacked entity is a Player.

    if (!CombatUtils.isPvP(event))
        return;
}
```
The second method provides PvPManager compatibility, you give the method 2 Players(or PvPlayers) and it will tell you if PvPManager would block this attack or let it pass. It returns a CancelResult. Example:
```java
Player attacker;
Player defender;
// This result can be several things, you can take a look at the Enum in CombatUtils class

CancelResult result = CombatUtils.tryCancel(attacker, defender);
// Basically if the result is CancelResult.FAIL or CancelResult.FAIL_OVERRIDE it means PvPManager would not block this
// attack. If it's not one of those two, then it would get blocked. You could use this information to respect PvPManager
// settings if you wish.

if (result != CancelResult.FAIL && result != CancelResult.FAIL_OVERRIDE)
    attacker.sendMessage("PvPManager blocked this attack!");
```