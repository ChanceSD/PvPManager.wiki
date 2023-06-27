# Installation
Installing PvPManager is very simple:
* Place PvPManager.jar inside your /plugins/ folder and start your server
* Edit the config.yml inside /plugins/PvPManager/
* Run `/pmr reload` and your changes are deployed instantly

You pretty much never need to restart your server for any PvPManager config changes as everything is reloadable

# Further setup
By default players don't have access to toggling their PvP with `/pvp`  
This is usually what server owners want since they only allow certain ranks to disable pvp  
To allow this just check the appropriate [Permissions](https://github.com/ChanceSD/PvPManager/wiki/Permissions) and assign them in your permissions plugin  
Currently the permission to be able to toggle PvP is `pvpmanager.pvpstatus.change`

All the other major features are enabled by default, such as combat tagging, newbie protection, anti border hopping, and can be configured in the [config file](https://github.com/ChanceSD/PvPManager/blob/master/pvpmanager/src/main/resources/config.yml)  

You might also want to change your language, simply run `/pmr locale [your desired locale]`  
This will reset your current messages file and replace it with a translated one. [Help complete our translations](https://crowdin.com/project/pvpmanager)