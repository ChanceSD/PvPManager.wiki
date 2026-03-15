Welcome to the PvPManager wiki!  

List of all permissions: [Permissions](https://github.com/ChanceSD/PvPManager/wiki/Permissions)  
List of placeholders: [Placeholders](https://github.com/ChanceSD/PvPManager/wiki/PlaceHolderAPI)  
Setting up safezones and flags: [Safezones and Flags](https://github.com/ChanceSD/PvPManager/wiki/WorldGuard-safezones-and-flags)  

For Developers that want to use PvPManager's API: [Developer API](https://github.com/ChanceSD/PvPManager/wiki/Developer-API)  
To figure out why player damage is being blocked: [Debug PvP Damage](https://github.com/ChanceSD/PvPManager/wiki/Debugging-a-PvP-damage-issue)

# Installation
* Place PvPManager.jar inside your /plugins/ folder and start your server
* Edit the config.yml inside /plugins/PvPManager/
* Run `/pmr reload` and your changes are instantly deployed

You don't need to restart your server for any PvPManager config changes as everything is reloadable

# Further setup
By default players are not allowed to toggle their own PvP with `/pvp` - **Permission** `pvpmanager.command.pvp`  
This is usually what server owners want since they only allow certain ranks to disable pvp.  
Check the appropriate [Permissions](https://github.com/ChanceSD/PvPManager/wiki/Permissions) and assign them in your permissions plugin.  

Most major features are enabled by default, such as combat tagging, newbie protection, anti border hopping, and can be tuned in the [config file](https://github.com/ChanceSD/PvPManager/wiki/Configuration)  

You might want to change your language, simply run `/pmr locale [your desired locale]`  
This will remove your current message file and replace it with a translated one. [Help complete our translations](https://crwd.in/pvpmanager/e1e574dc7efcce2169a0bde87684d02c2548888)

## Frequently Asked Questions
### When both players are tagged they can attack each other even though they shouldn't
> The config option named `Vulnerable` allows two tagged players to attack each other no matter what, even inside safezones.  
> If that causes issues for you, because it bypasses other plugin protections, etc, the easy fix is to simply set `Vulnerable` to false

### The plugin is enabled but nothing happens
> Assuming there are no console errors, you are an admin and might have OP permissions that make you not get combat tagged, punished, etc. You can check this by using `/pvpinfo` and looking at your exemptions.  
> Try testing the plugin with non admin players or remove/deny the exempt permissions from yourself.

### Players have PvP disabled but can still PvP
> There are usually two reasons for this to happen:  
> 1 - You used the `/pvpoverride` command, which is an admin command to allow you to attack everyone and everywhere.  
> 2 - You are inside a WorldGuard region with the PvP flag set to ALLOW. This causes PvPManager to force enable your PvP.  
> You can change this behavior by setting `WorldGuard overrides` to false in the config.

### When players have PvP disabled they can still get attacked by XXX enchant/skill from YYY plugin
> The odds are this is an issue with the enchant plugin, PvPManager cancels the entity damage by entity event, enchant/skill plugins should call a damage event and check if it's cancelled before applying their damages.

