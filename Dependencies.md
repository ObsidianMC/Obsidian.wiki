### What are plugin dependencies

Plugin dependencies are other loaded plugins, which you can reference and use in your code. In this article you can find out how to reference them through [PluginBase](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/PluginBase.cs). Another way is using [dependency wrappers](https://github.com/ObsidianServer/Obsidian/wiki/Dependency-wrapper).

### How to reference dependencies

You can reference plugins by adding a property/field of type [PluginBase](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/PluginBase.cs) and applying [DependencyAttribute](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/DependencyAttribute.cs) on it. When another plugin is loaded and matches the name of your property/field name, it will be injected automatically.

```cs
[Dependency]
public PluginBase AnotherPlugin { get; set; }
```
_AnotherPlugin is going to be `null`, until plugin named "AnotherPlugin" is loaded._

***

If you want to name your property/field differently than the target dependency, you can use [AliasAttribute](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/AliasAttribute.cs) as in the example:

```cs
[Dependency, Alias("AnotherPlugin")]
public PluginBase MyDependency { get; set; }
```

_Aliases can match both class name and [PluginAttribute](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/PluginAttribute.cs) name of the dependency._

***

All dependencies are "required" by default. Your plugin won't load until all required dependencies are present. You can set dependency to be optional like so:

```cs
[Dependency(Optional = true)]
public PluginBase AnotherPlugin { get; set; }
```

_Don't forget to check optional dependencies for `null`, since their presence is not guaranteed._

***

Since older versions of plugins may be missing certain functionality that you need, you can set minimal dependency version. All plugins with lower version will be ignored, even if their name matches.

```cs
[Dependency(MinVersion = "2.0")]
public PluginBase AnotherPlugin { get; set; }
```

_The version string should contain major, minor, [build], and [revision] numbers, split by a period character ('.')_

### How to use dependencies

You can obtain dependencies full information with [PluginBase](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/PluginBase.cs).[Info](https://github.com/ObsidianServer/Obsidian/blob/master/Obsidian.API/Plugins/PluginBase.cs#L14)

Calling dependencies methods can be done with `object Invoke(string, object[])`, `object InvokeAsync(string, object[])` or generic `T Invoke<T>(string, object[])`, `Task<T> InvokeAsync<T>(string, object[])`:

```cs
if (dependency != null)
{
    int sum = dependency.Invoke<int>("Add", 1, 2);
}
```

Since this approach is using reflection, it's rather slow. For frequent calls you should cache delegate obtained with `T GetMethod<T>(string, Type[])`. There are special methods for obtaining property getters and setters - `Func<T> GetPropertyGetter<T>(string)` and `Action<T> GetPropertySetter<T>(string)`.

```cs
var addMethod = dependency.GetMethod<Func<int, int, int>>("Add", new[] { typeof(int), typeof(int) });
int result = addMethod(1, 2);

var getFoo = dependency.GetPropertyGetter<int>("Foo");
int foo = getFoo();

var setBar = dependency.GetPropertySetter<int>("Bar");
setBar(foo);
```

For more complex scenarios, it's convenient to use [dependency wrappers](https://github.com/ObsidianServer/Obsidian/wiki/Dependency-wrapper).