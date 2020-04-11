# Permissions
(This is a copy from https://dev.bukkit.org/projects/pvpmanager/pages/permissions and is still outdated)
## Groups:
* pvpmanager.admin:
  * pvpmanager.reload
  * pvpmanager.user
  * pvpmanager.override
  * pvpmanager.sign
  * pvpmanager.info.others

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
pvpmanager.override - Enables a player to override PvP being off in a world  
pvpmanager.nocombat - Exempts a player from being placed in combat  
pvpmanager.nopvp - Players with this permission always have PvP disabled  
pvpmanager.nodisable - Players with this permission don't get fly, gamemode and disguises disabled on PvP  
pvpmanager.nokillabuse - Players with this permission don't get punished by kill abuse  


## More Info
All PvPmanager permissions are here. I created 2 groups for easy use, pvpmanager.user permission has all the permissions i consider a default user should have and for admins pvpmanager.admin has all the permissions possible except for the following 4 permissions:

The permission pvpmanager.override is useful if you have the PvPTimer feature enabled in the config and allows for a player to PvP at any time. It overrides even other plugins like WorldGuard. This permission is enabled by default for Op's.

The permission pvpmanager.nocombat makes players with this permission not being placed in combat when they attack someone or are attacked. This permission is enabled by default for Op's.

The permission pvpmanager.nodisable makes players with this permission not having fly, gamemode and disguises disabled when they hit someone (if enabled in config). This permission is enabled by default for Op's.

The permission pvpmanager.nopvp makes players with this permission not being able to be attacked or attack someone, but they still can enable PvP if they have permission to do /pvp. This permission is not enabled by default for Op's.