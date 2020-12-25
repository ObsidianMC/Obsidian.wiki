### Warning!

You shouldn't implement `IChatMessage` interface. Use `IChatMessage.CreateNew` method to create new instance instead.

### How to create chat message

There are multiple ways of doing this:
```cs
var chatMessage = IChatMessage.Empty;
```

```cs
var chatMessage = IChatMessage.Simple("Hello World!");

chatMessage = IChatMessage.Simple("Hello World!", ChatColor.Gold);
```

```cs
var chatMessage = IChatMessage.CreateNew().AppendText("Hello World!");

chatMessage = IChatMessage.CreateNew().AppendText("Hello World!", ChatColor.Gold);
```

### How to send chat message

The most basic ways of sending chat messages are with `IPlayer`:
```cs
await player.SendMessageAsync(chatMessage);
```

or with `IServer`:
```cs
await server.BroadcastAsync(chatMessage);
```

### Adding colors

You can add color codes directly into chat message. For example `"§aHello §fWorld!"`.

Another way is using `ChatColor` like so: `$"{ChatColor.BrightGreen}Hello {ChatColor.White}World!"`.

This is a list of chat colors and corresponding color codes:

| ChatColor   | Color code |
|-------------|------------|
| Black       | §0         |
| DarkBlue    | §1         |
| DarkGreen   | §2         |
| DarkCyan    | §3         |
| DarkRed     | §4         |
| Purple      | §5         |
| Gold        | §6         |
| Gray        | §7         |
| DarkGray    | §8         |
| Blue        | §9         |
| BrightGreen | §a         |
| Cyan        | §b         |
| Red         | §c         |
| Pink        | §d         |
| Yellow      | §e         |
| White       | §f         |

### Adding events
Events can be added to text with `ITextComponent`'s. Same as with `IChatMessage`, you shouldn't implement this interface, but use `CreateNew` method instead.
```cs
var textComponent = ITextComponent.CreateNew(ETextAction.ShowText, "☺");
```

where `ETextAction` can be one of the following:
* OpenUrl
* RunCommand
* SuggestCommand
* ChangePage
* ShowText
* ShowItem
* ShowEntity

Then you can set the component to be activated upon Click/Hover event as in the example:
```cs
var chatMessage = IChatMessage.CreateNew();

chatMessage.ClickEvent = textComponent;
// or
chatMessage.HoverEvent = textComponent;
```

There is a short way of writing it:
```cs
var chatMessage = IChatMessage.CreateNew()
    .WithHoverAction(ETextAction.ShowText, "☺")
    // or
    .WithClickAction(ETextAction.ShowText, "☺");
```

### Extras
You may want your event to only affect one part of the chat message. It is achievable by splitting your chat message into extras, then appending those. For this you should use `AddExtra(IChatMessage)` method. See the example:
```cs
var chatMessage = IChatMessage.Simple("If you want to see something, hover over ")
        .AddExtra(IChatMessage.Simple("this", ChatColor.BrightGreen).WithHoverAction(ETextAction.ShowText, "Amazing!"));
```