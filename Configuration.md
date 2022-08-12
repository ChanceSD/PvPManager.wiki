The latest version of the config file can be found on this link: [here](https://github.com/ChanceSD/PvPManager/blob/master/PvPManager/src/main/resources/config.yml)  
That is what you will see in your /plugins/PvPManager folder along with a users, messages and log file.  
See below for a brief description of each file.

## config.yml
The **config comments** have a very detailed explanation of every feature, so if you have questions about a certain section you can usually search the comments above said section. They all start with an # character, followed by the config option and it's description.  
After editing the config you can simply reload the plugin by using **/pmr reload** or **/pvpmanager reload** and new settings will apply instantly  

## messages.properties
The **messages.properties** file is where you can customize most messages sent ingame by the plugin. But before you do so, in case you speak non English languages you should first change the locale in the config, reload the plugin and only then edit the new messages file which will have some messages already translated for you.  
You can **disable any specific message** by deleting everything after the equals(=) symbol, this will stop the message from showing ingame.  
You can use regular color codes such as &4 and HEX color codes such as &#FFFFFF if your Minecraft versions supports those.

Also please help translate PvPManager to your language:  
**[Pull Requests](https://github.com/NoChanceSD/PvPManager/pulls) with missing translations are welcome!** [Check this folder for all locales](https://github.com/NoChanceSD/PvPManager/tree/master/PvPManager/src/main/resources/locale)

## users.yml
The **users file** shouldn't be touched, it functions like a database for the plugin and will be reset if it is corrupt although if you know what you're doing you can safely delete entries and then reload the plugin.

## combatlogs.log
This file will log every player that "combat logged", meaning players that logged out during combat, along with the time and date it happened. This can be useful if you need to verify if someone is constantly logging out.

If you have any further questions you can ask in [this thread](https://www.spigotmc.org/threads/pvpmanager.25420/) or in [Discord](https://discord.gg/QFTjs3g)
