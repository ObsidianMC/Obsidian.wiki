## Services list

| Service | Description |
|---------|-------------|
|[IDiagnoser](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/IDiagnoser.cs)|Used for process diagnoses.|
|[IFileReader](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/IFileReader.cs)|Used for reading from files.|
|[IFileWriter](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/IFileWriter.cs)|Used for creating and writing to files.|
|[ILogger](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/ILogger.cs)|Used to perform logging.|
|[INativeLoader](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/INativeLoader.cs)|Used for loading and using native libraries.|
|[INetworkClient](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/INetworkClient.cs)|_Not implemented_|

_List is not final, more services will be added in the future._

## How to use services
If marked with [InjectAttribute](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/InjectAttribute.cs), services are automatically injected when the plugin is loaded. Some services have [IsUsable](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/Common/ISecuredService.cs#L13) property, meaning that they need a certain permission to be used. If you call security-critical method when service isn't usable, [SecurityException](https://docs.microsoft.com/en-us/dotnet/api/system.security.securityexception?view=net-5.0) will be thrown.

```cs
public class MyFirstPlugin : PluginBase
{
    [Inject] public IFileWriter FileWriter { get; set; }

    public async Task OnLoad(IServer server)
    {
        if (FileWriter.IsUsable)
        {
            FileWriter.WriteAllText("file.txt", "content");
        }
    }
}
```