⚠️ **If some plugin is not in the list, then this plugin has not been tested**  

_Thanks **Elsa** from [RpgMakerWeb forum](https://forums.rpgmakerweb.com) for this list_

***

### Plugin list with issues    

1. **Battle Engine Core**
_Yanfly's Battle Engine Core has to be turned off. If you have it turned on, battles do load but any player connecting to the host does not get updates on health/mana usage. I.E. If player 1 takes damage from a monster, player 2 doesn't see this. So for now, Battle Engine Core has to be turned off (this includes any plugins that require it as well)._  
⚠️ Works well in [Multiplayer GameMode](https://github.com/KageDesu/AlphaNET/wiki/Multiplayer-Game-Mode) 

2. **Victory Aftermath**
_Yanfly's Victory Aftermath plugin has to be turned off. If you have it enabled when a battle is won it desyncs everyone that isn't the host, and the host gets stuck "waiting for players." So something is conflicting in there. This means that the Aftermath Level Up plugin also has to be turned off._

3. **Shop Menu Core**
_Yanfly's Shop Menu Core plugin has to be turned off. If it is on and someone clicks on the shop, they get stuck with an error that continuously pops up and they cannot leave the shop. This means that the More Currencies plugin also has to be turned off._

4. **Battle Statistics**
_Yanfly's Battle Statistics has to be turned off. I assume this issue is actually because of his plugin and not Pheonix's, but I'll report it regardless. If this plugin is turned on only the host gets their statistics updated and because of that, the very next battle you do will crash the game with uncaught errors. (Note that this is only the case in cooperative mode. It works just fine in multiplayer mode)._

5. **Party System**
_Yanfly's Party System and Row Formation plugin have to be turned off. If they're turned on, the game automatically errors when someone tries to connect to the host._


***


### Plugin list without issues     

* Core Engine
* Base Param Control
* Class Base Param
* Extra Param Formula
* Message Core
* Message Pack 1
* Message Pack 2
* Save Core
* Self Switches and Variables
* Special Param Formula
* Battle AI Core
* Battle Status Window
* Buff States Core
* States Categories
* Damage Core
* Armour Scaling
* Critical Control
* Element Core
* Extra Enemy Drops
* Overkill Bonus
* Target Core
* Taunt
* Item Core
* Attach Augments ⚠️ _(doesn't crash with enabled, but not tested functionality)_
* Item Disassemble ⚠️ _(doesn't crash with enabled, but not tested functionality)_
* Item Categories
* Item Picture
* Item Upgrade Slots
* Item Synthesis ⚠️ _(doesn't crash with enabled, but not tested functionality)_
* Skill Core
* Skill Master Levels
* Equip Core
* Status Menu Core
* More Status Pages
* Profile Status Page
* Auto Passive States
* Passive Auras
* Enemy Levels
* Enhanced TP
* More TP Modes
* Quest Journal ⚠️ _(It does properly separate quest based on who collected them and does not give an accepted quest to everyone, so everyone must accept it)._
* More Quests
* FPS Sync
* Event Mini Label
* Icon Balloons
* Region Restrictions
* Swap Enemies