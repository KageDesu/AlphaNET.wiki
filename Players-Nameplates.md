⚠️ Available since build 800

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/1.png)

### Display mode

Plugin parameters -> UI Settings -> **Nameplate display mode**  
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-11-20_21-11-10.png)

* `Others` - nameplates above all network players (except your actor)
* `All` - nameplates above all (and your actor)
* `None` - nameplates disabled

### JSON Configuration

All JSON configuration files place: 📁 __RPG Maker MV Project__/data/ANET/

**Configuration file name**: `CharNameplate.json`  
[Download default file](https://www.dropbox.com/s/o5a5z5x1ywexwjf/CharNameplate.json?dl=0)

***

**Configuration elements**:  

`backPicture` - String or `null`  
Background picture name (form picture 📁)  

_Other elements have clear names and do not need to be described_

### Changing styles for each actors

**Script call**: `uAPI.setNameplateStyle(actorId, styleId)`  
⚠️ Synchronized through network automatically  

`styleId` - number of code block in JSON file (from 0) or null (default style)  

### Examples
[Download](https://www.dropbox.com/s/ubd7x1h2xbeh1ht/CharNameplatesExamples.rar?dl=0)




