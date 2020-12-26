_You should read about [dependencies](https://github.com/ObsidianServer/Obsidian/wiki/Dependencies) first._

### Why wrappers?

Let's say that you want to use this plugin as a dependency:

```cs
public class CarPlugin : PluginBase
{
    public string CarName { get; set; }
    public void StartEngine() { /* CODE */ }
}
```

...and you need to access both `CarName` and `StartEngine`.


Normally you might do something like this:

```cs
public class MyPlugin : PluginBase
{
    [Dependency]
    public PluginBase CarPlugin { get; set; }

    private Func<string> getCarName;
    private Action<string> setCarName;
    private Action startEngine;

    public void OnLoad(IServer server)
    {
        getCarName = CarPlugin.GetPropertyGetter<string>("CarName");
        setCarName = CarPlugin.GetPropertySetter<string>("CarName");
        startEngine = CarPlugin.GetMethod<Action>("StartEngine");
    }
}
```

**But there is a better way!**

***

All you need to do is make new class that derives from [PluginWrapper](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/PluginWrapper.cs) with name-matching properties and use that as a dependency instead!

```cs
public class MyPlugin : PluginBase
{
    [Dependency]
    public CarPluginWrapper CarPlugin { get; set; }

    public class CarPluginWrapper : PluginWrapper
    {
        public Func<string> get_CarName { get; set; }
        public Action<string> set_CarName { get; set; }
        public Action StartEngine { get; set; }
    }
}
```

Property names don't need to match if you use [AliasAttribute](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/AliasAttribute.cs):

```cs
public class CarPluginWrapper : PluginWrapper
{
    [Alias("get_CarName")]
    public Func<string> GetCarName { get; set; }
    [Alias("set_CarName")]
    public Action<string> SetCarName { get; set; }
    public Action StartEngine { get; set; }
}
```

Then you can even simulate accessing properties like so:

```cs
public class CarPluginWrapper : PluginWrapper
{
    [Alias("get_CarName")]
    private Func<string> GetCarName { get; set; }
    [Alias("set_CarName")]
    private Action<string> SetCarName { get; set; }
    
    public string CarName { get => GetCarName(); set => SetCarName(value); }
}
```