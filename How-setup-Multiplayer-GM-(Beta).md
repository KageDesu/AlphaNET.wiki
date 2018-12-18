⚠️ This manual only for Alpha NET  **v0.7.900**

### Plugin Settings

1. Go to Alpha NET plugin parameters
2. Select `Multiplayer` Game Mode
3. Set `Common Event ID` for PvP battle end (_optional_)

![](https://github.com/KageDesu/TestRepo/blob/master/2018-12-18_19-41-59.jpg)
 
### PvP Battle

For starting PvP two players need to be facing each other, then someone press Enter or Mouse Click on another  

![](https://github.com/KageDesu/TestRepo/blob/master/2018-12-18_19-43-45.jpg)  

When battle ends, Common Event will be called (_if you set it in plugin parameters_)  
⚠️ Common Event called only for players clients who been battle participants  

For determining after battle results use condition with script call  
`uAPI.isPvPWin` - return  true, if this player wins battle  
`uAPI.isPvPLoose` - return true if this player loose battle  

![](https://github.com/KageDesu/TestRepo/blob/master/2018-12-18_19-43-13.jpg)  

### Battlers (Actors) Images in Battle  
Image must be in 📂 img/enemies   
Name is **Actor Character image name** + **character index**  
_like `Actor1_1` for Harold_  

⚠️ By default in standard MV resources not images for all Actors!

### Global Events  

⚠️ In multiplayer game mode `Global` events works like simple events ⚠️ 

### Variables and Switches synchronization  

Players can be on different maps, therefore use `NET virtual` command instead `NET sync` for changes **variables** (or **switches**), which you want synchronize between all. `NET sync` works too, but `NET virtual` more strong, because not depends on map.   





 


