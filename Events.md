All currently available events: (_more will be added in the future_)
| Event                 | Arguments                    | Description                                                       |
|-----------------------|------------------------------|-------------------------------------------------------------------|
| OnLoad                | IServer                      | Gets called when the plugin loads for the first time              |
| OnIncomingChatMessage | IncomingChatMessageEventArgs | Gets called when client sends a chat message to the server        |
| OnInventoryClick      | InventoryClickEventArgs      | Gets called when player clicks on a slot in a window              |
| OnPermissionGranted   | PermissionGrantedEventArgs   | Gets called when player is granted a permission                   |
| OnPermissionRevoked   | PermissionRevokedEventArgs   | Gets called when player has permission revoked                    |
| OnPlayerJoin          | PlayerJoinEventArgs          | Gets called when player joins the server (before chunks get sent) |
| OnPlayerLeave         | PlayerLeaveEventArgs         | Gets called after player leaves the server                        |
| OnPlayerTeleported    | PlayerTeleportEventArgs      | Gets called when player gets teleported                           |
| OnServerStatusRequest | ServerStatusRequestEventArgs | Gets called when client asks for server state                     |
| OnServerTick          |                              | Gets called at the beginning of each server tick                  |

At the moment, all events (except for OnLoad) must return [Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0).
If your method doesn't need to be asynchronous, you can return [Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0).[CompletedTask](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.completedtask?view=net-5.0#System_Threading_Tasks_Task_CompletedTask)