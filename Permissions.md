_This article is about plugin permissions. Not to be confused with player or command permissions._

### Why plugin permissions?

Plugins could potentially contain malicious code. To avoid plugins from accessing local files, sending network requests, running subprocesses, compiling their own code etc., we added plugin permission system. Server owner can grant and revoke permissions to do security-critical actions for each plugin. If your plugin references libraries like `System.IO` or `System.Reflection`, it needs corresponding permissions to be granted in order to run.

### Secured Services

If you want your plugin to run, even though it's missing some permissions, you can use secured services. You can read more about services [here](https://github.com/ObsidianServer/Obsidian/wiki/Services). Secured services should provide an alternative to security-critical system libraries. If your plugin doesn't have permissions to use such service, calling it's methods with throw [SecurityException](https://docs.microsoft.com/en-us/dotnet/api/system.security.securityexception?view=net-5.0). You can check whether you have permissions to use the service through the [ISecuredService](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/Common/ISecuredService.cs).[IsUsable](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/Services/Common/ISecuredService.cs#L13) property. List of ALL services can be found [here](https://github.com/ObsidianServer/Obsidian/wiki/Services).

Some methods in secured services are usable even when IsUsable is `false`, because they are not security-critical themselves. You can tell by the "Exceptions:" in method description:

[[images/secured_service_call.jpg]]

### Permissions list

| Permission          | Description                                                          |
|---------------------|----------------------------------------------------------------------|
| CanWrite            | Allows writing to files.                                             |
| CanRead             | Allows reading from files.                                           |
| NetworkAccess       | Allows performing actions over network.                              |
| Interop             | Allows using native libraries.                                       |
| Reflection          | Allows performing reflection.                                        |
| RunningSubprocesses | Allows using System.Diagnostics and System.Runtime.Loader libraries. |
| Compilation         | Allows using Microsoft.CodeAnalysis and related libraries.           |
| ThirdPartyLibraries | Allows using 3rd party libraries.                                    |