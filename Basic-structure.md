## PluginBase
All plugins must derive from [PluginBase](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/PluginBase.cs) class. This is important for receiving events and making the plugin work as a dependency for other plugins. It is the only requirement.

```cs
public class MyFirstPlugin : PluginBase
{
}
```

## PluginAttribute
You should add [PluginAttribute](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/PluginAttribute.cs) to provide more information about your plugin.

```cs
[Plugin(Name = "My First Plugin", Version = "1.0")]
public class MyFirstPlugin : PluginBase
{
}
```

You can obtain this information at runtime through the [Info](https://github.com/ObsidianServer/Obsidian/blob/01d1117ea287ebf870d297312187b426e67bd8eb/Obsidian.API/Plugins/PluginBase.cs#L14) property.

## Events
Plugin class can contain methods with specific signature, which will be called when certain events occur on the server. Read more about events [here](https://github.com/ObsidianServer/Obsidian/wiki/Events).

```cs
public async Task OnPlayerJoin(PlayerJoinEventArgs playerJoinEvent)
{
    var player = playerJoinEvent.Player;
    await player.SendMessageAsync(IChatMessage.Simple($"Welcome {player.Username}!"));
}
```

## Services
Obsidian provides services, each one with specific functionality. If marked with [InjectAttribute](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/InjectAttribute.cs), they are automatically injected when the plugin is loaded. Read more about services [here](https://github.com/ObsidianServer/Obsidian/wiki/Services).

```cs
public class MyFirstPlugin : PluginBase
{
    [Inject] public ILogger Logger { get; set; }
}
```