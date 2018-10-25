To work with data, the GameData class is used.<br>
And also there are 2 classes heirs of GameData.<br>
This GameManager and LocalLevels.<br>
## GameData<br>
_The main class contains methods for loading and saving data._<br>
Contains 2 constructor.
1. Accepts the **GameDataType** enumeration and loads either the CCGameManager.dat file or the CCLocalLevels.dat file. depending on the parameter constructor.<br>
2. Accepts the string (Full path to the file) and loads it.<br>
```cs
GameData data = new GameData(GameDataType.GameManager);
//Or
GameData data = new GameData(GameDataType.LocalLevels);
//Or
GameData data = new GameData(@"D:\GeometryDashFileData.dat");
```
Loaded data is stored in the variable **DataPlist** which is a class **Plist**.
```cs
float VolumeBackground = data.DataPlist["bgVolume"];
bool FullScreen = GameConvert.StringToBool(data.DataPlist["valueKeeper"]["gv_0025"], true);
```
And also contains 2 methods, **Load** and **Save**.<br>
**Load** - The file is loaded with the path to which is contained in the private variable GameDataFile that was created when the constructor was called.<br>
```cs
data.Load();
```
**Save** - Saves the data in the path specified in the GameDataFile variable or in the specified path in the parameter.<br>
Returns the result of saving. (Boolean).<br>
* true - Success.
* false - Failed.
```cs
//Saving data on the path by variable
data.Save();
//Saving data on the path by parametr
data.Save(@"D:\GeometryDashFileData.dat");
//Checks if the game is open and save or cancel.
bool saved = data.Save(true);
bool saved = data.Save(true, @"D:\GeometryDashFileData.dat");
if (saved)
    //Success
else
    //Failed
```
There are 2 more classes that are inherited from GameData.<br>
**GameManager** and **LocalLevels**.<br>
These classes contain properties from files in a convenient way.<br>
For example, what was higher:
```cs
GameManager data = new GameManager();
float VolumeBackground = data.MusicVolume;
bool FullScreen = data.FullScreen;
```