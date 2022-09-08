# Permissions
## Groups:
* pvpmanager.admin:
  * pvpmanager.reload
  * pvpmanager.user
  * pvpmanager.override
  * pvpmanager.info
  * pvpmanager.info.others
  * pvpmanager.pvpstatus.nocooldown

* pvpmanager.exempt:
  * pvpmanager.nocombattag
  * pvpmanager.nocombatlog
  * pvpmanager.nodisable
  * pvpmanager.nokillabuse
  * pvpmanager.nopvetag **(premium version)**

* pvpmanager.user:
  * pvpmanager.pvpstatus.change
  * pvpmanager.pvpstatus.self
  * pvpmanager.pvpstatus.others
  * pvpmanager.list
  * pvpmanager.menu

## All Permissions:
pvpmanager.pvpstatus.change - Allows changing PvP status between enabled and disabled  
pvpmanager.pvpstatus.self - Allows checking your current PvP status  
pvpmanager.pvpstatus.others - Allows checking other players PvP status  
pvpmanager.reload - Allows you to reload PvPManager  
pvpmanager.sign - Allows creating PvPManager signs  
pvpmanager.list - Allow use of /pvp list command  
pvpmanager.info - Allow use of /pvp info command  
pvpmanager.menu- Allow use of /pm command  
pvpmanager.override - Enables a player to override PvP in any region/protection  
pvpmanager.nocombattag - Exempts a player from being placed in combat  
pvpmanager.nopvetag - Exempts a player from being PvE tagged in combat  
pvpmanager.nocombatlog - Exempts a player from combat log punishments  
pvpmanager.forcepvp - Players with this permission always have PvP force enabled on login and world change  
pvpmanager.nopvp - Players with this permission always have PvP force disabled on login and world change  
pvpmanager.nodisable - Players with this permission don't get fly, gamemode and disguises disabled  
pvpmanager.nokillabuse - Players with this permission don't get punished by kill abuse  
pvpmanager.exempt.block.commands - Players with this permission can still use all commands while in combat


## More Info
I created 2 groups for easy use, `pvpmanager.user` permission has all the permissions I consider a default user should have and for admins `pvpmanager.admin` has all the permissions possible except for the following 4 permissions:

The permission `pvpmanager.override` is useful if you have the PvPTimer feature enabled in the config and allows for a player to PvP at any time. It overrides even other plugins like WorldGuard. This permission is enabled by default for Op's.

The permission `pvpmanager.nocombattag` makes players with this permission not being placed in combat when they attack someone or are attacked.

The permission `pvpmanager.nodisable` makes players with this permission not having fly, gamemode and disguises disabled when they hit someone (if enabled in config).

The permission `pvpmanager.nopvp` makes players with this permission not being able to be attacked or attack someone, essentially PvP gets toggled off for them and they can't toggle it back on.