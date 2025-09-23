There are 2 groups for an easy setup, `pvpmanager.exempt` has all the bypass permissions for special users and for admins `pvpmanager.admin` which contains most of the permissions available.  
Obviously you can ignore these groups and give individual [permissions](https://github.com/ChanceSD/PvPManager/wiki/Permissions#all-permissions) to a player.

The permission `pvpmanager.command.override` is useful for admins, as it allows for a player to PvP at any time, regardless of protections.  
It overrides even other plugins like WorldGuard. This permission is enabled by default for OPs.  
Needs to be activated by using the command `/pvpoverride`

## Groups
* **pvpmanager.admin**
  * pvpmanager.command.announce
  * pvpmanager.command.newbie
  * pvpmanager.command.override
  * pvpmanager.command.pvp
  * pvpmanager.command.pvp.others
  * pvpmanager.command.pvpglobal
  * pvpmanager.command.pvpgrant
  * pvpmanager.command.pvpungrant
  * pvpmanager.command.pvpinfo
  * pvpmanager.command.pvpinfo.others
  * pvpmanager.command.pvplist
  * pvpmanager.command.pvpstatus
  * pvpmanager.command.pvpstatus.others
  * pvpmanager.command.soup
  * pvpmanager.command.tag
  * pvpmanager.command.tag.others
  * pvpmanager.command.teleportoverride
  * pvpmanager.command.untag
  * pvpmanager.exempt.pvptogglecooldown

* **pvpmanager.exempt**
  * pvpmanager.exempt.blockcommands
  * pvpmanager.exempt.combatlog
  * pvpmanager.exempt.combattag
  * pvpmanager.exempt.disableactions
  * pvpmanager.exempt.killabuse
  * pvpmanager.exempt.nopvetag **`(premium version)`**
  * pvpmanager.exempt.respawnprotection
  * pvpmanager.exempt.pvptogglecooldown
  * pvpmanager.exempt.spawnnpc **`(premium version)`**

## All Permissions
### Command Permissions
pvpmanager.command.announce - Allows access to the announce command  
pvpmanager.command.newbie - Allows access to newbie management commands (add, remove, checktime others)  
pvpmanager.command.override - Allows access to the pvpoverride command  
pvpmanager.command.pvp - Allows toggling your own PvP status  
pvpmanager.command.pvp.others - Allows toggling other players' PvP status  
pvpmanager.command.pvpglobal - Allows access to the pvpglobal command  
pvpmanager.command.pvpgrant - Allows access to the pvpgrant command  
pvpmanager.command.pvpungrant - Allows access to the pvpungrant command  
pvpmanager.command.pvpinfo - Allows viewing your own PvP information  
pvpmanager.command.pvpinfo.others - Allows viewing other players' PvP information  
pvpmanager.command.pvplist - Allows access to the pvplist command  
pvpmanager.command.pvpstatus - Allows checking your own PvP status  
pvpmanager.command.pvpstatus.others - Allows checking other players' PvP status  
pvpmanager.command.soup - Allows access to the soup command  
pvpmanager.command.tag - Allows tagging yourself in combat  
pvpmanager.command.tag.others - Allows tagging other players in combat  
pvpmanager.command.teleportoverride - Allows access to the teleportoverride command  
pvpmanager.command.untag - Allows access to the untag command  

> The main `/pvpmanager` help command has no permission requirement. 

### Bypass Permissions
pvpmanager.exempt.blockcommands - Players with this permission can use commands while tagged  
pvpmanager.exempt.combatlog - Exempts a player from combat log punishments  
pvpmanager.exempt.combattag - Exempts a player from being tagged in combat  
pvpmanager.exempt.disableactions - Players with this permission don't get fly and gamemode disabled  
pvpmanager.exempt.killabuse - Players with this permission don't get punished by kill abuse  
pvpmanager.exempt.nopvetag - Exempts a player from being PvE tagged in combat **`(premium version)`**  
pvpmanager.exempt.respawnprotection - Players with this permission do not get respawn protection  
pvpmanager.exempt.pvptogglecooldown - No cooldown for pvp toggle command  
pvpmanager.exempt.spawnnpc - Doesn't spawn a combat log NPC for the player **`(premium version)`**  
