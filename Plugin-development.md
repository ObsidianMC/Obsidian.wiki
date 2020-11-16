## Setup environment
You can follow this [guide](https://github.com/ObsidianServer/ObsidianPlugin/blob/main/README.md) to setup your development environment.

TLDR: setup .NET 5 project that references Obsidian.API

## Write your first plugin
Here is a sample plugin that you can start with:

```cs
using Obsidian.API;
using Obsidian.API.Plugins;
using Obsidian.API.Plugins.Services;

[Plugin(Name = "My First Plugin", Version = "1.0", Authors = "Plugin developer", Description = "My first plugin.")]
public class MyFirstPlugin : PluginBase
{
    [Inject] public ILogger Logger { get; set; }

    public async Task OnLoad(IServer server)
    {
        Logger.Log($"{Info.Name} loaded! Hello {server.DefaultWorld.Name}!");
    }
}
```

Explore other pages to find out more about plugin development.