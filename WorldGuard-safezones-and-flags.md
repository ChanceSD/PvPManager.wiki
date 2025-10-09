## Safezones

The glass block barrier is only available on the [premium version](https://www.spigotmc.org/resources/pvpmanager.10610/) while pushback is present in both free and premium.

Setting up a safezone is very simple: **A region needs to have the WorldGuard pvp flag set to DENY**  
<img width="482" height="22" alt="image" src="https://github.com/user-attachments/assets/6aa9e368-ea66-4d73-9e39-420de204337f" />  
Which should already be the case for all your safezones.  
When a player tries to cross into that region they will get pushed or face a block barrier.

There is support for other region plugins, such as claim plugins (Griefprevention, etc), with the premium version supporting more plugins than the free one.  

#### Block Barrier
![Recording2025-09-28003144-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/65565daa-499f-40ae-a8fc-eab2952e0c9c)

#### Pushback
![Recording2025-09-28003918-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/063d88c4-67a7-45da-8af3-a31690969b8a)

> Developers will be able to register their own region plugins so they can be recognized as safezones soon.  
> In the meantime, they can also submit pull requests adding support for their plugin.  
> Let me know if you're a dev and have questions about this.  

## Flags
Currently there is only one flag: **pvp-protection**. When set to deny it will remove a player's protection once they enter.
<img width="606" height="38" alt="image" src="https://github.com/user-attachments/assets/59cf8492-8f11-4d67-b926-aefae1c5f6ae" />

There are plans to add more custom flags, open to suggestions

