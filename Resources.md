You can load some resource of `Resource` directory of the game

Currently supported:
- Official levels

First you have to create resource instance with your directory
```cs
var resources = new GameResources(@"C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\Resources");
```

Then you can do anything with them

### Load official levels

```cs
var level = await resources.GetLevelAsync(OfficialLevel.Jumper);
Console.WriteLine(level.Blocks.Count);
```