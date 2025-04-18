# Developer guide
This part of documentation covers common usage scenarios for extension developers, conventions for interface implementations and inner SLCS mechanisms.

## Custom permissions resolver
Permissions resolvers are used by SLCS plugin to check player permissions in many situations. The plugin uses server configuration to decide which implementation should be used. The default permissions resolver provided with the plugin uses in-game permissions system. In order to add support for custom permissions, a new permissions resolver implementation must be created. This can be achieved by creating a class implementing `SLCommandScript.Core.Permissions.IPermissionsResolver` interface.

### IPermissionsResolver members
```csharp
public bool CheckPermission(ICommandSender sender, string permission, out string message)
```
Performs the permissions check operation. Case-insensitivity is recommended.

#### Params
- `sender` The command sender whose permissions are checked.
- `permission` The name of permission to check.
- `message` Is used to provide an error message if something unexpected happened. Should be set to `null` when no issues occurred, other values cause tokenization error regardless of the result.

#### Return
Should return `true` when command sender passed permission check and `false` otherwise.

## Custom scripts loader
Scripts loader is responsible for managing scripts at runtime and the used scripting language pipeline. Plugin configuration allows you to choose which scripts loader should be loaded with the plugin. The default provided implementation works on server's local file system exactly as described in this documentation and applies standard unmodified SLCS language pipeline. Using a custom scripts loader implementation can change the way how scripts are managed on the server and how SLCS interpreter behaves. If you want to you can use a custom scripts loader to replace SLCS with a completely different scripting language. To create a custom scripts loader implement `SLCommandScript.Core.IScriptsLoader` interface.

> [!TIP]
> `SLCommandScript.Core.Commands.CommandsUtils` static class provides functions that can be handy when making new scripts loader implementation.

### IScriptsLoader members
```csharp
public string LoaderName { get; }
```
Provides the loader's displayable name.

```csharp
public string LoaderVersion { get; }
```
Provides the loader's displayable version number.

```csharp
public string LoaderAuthor { get; }
```
Provides the loader's author information.

```csharp
public void InitScriptsLoader(object plugin, PluginHandler handler, ScriptsLoaderConfig loaderConfig)
```
Use this method to initialize scripts loading and language pipeline.

#### Params
- `plugin` Reference to SLCS plugin object. Can be used to register event handlers.
- `handler` Reference to SLCS plugin handler. Can be used to retrieve plugin file paths and other additional plugin details.
- `loaderConfig` Stores currently loaded configuration. The behavior of the loader should be adjusted accordibgly to values contained inside.

```csharp
public void Dispose()
```
Should cleanup resources and disable all language pipeline and scripts features. Consider utilizing proper [Dispose Pattern](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/dispose-pattern) when implementing this method.

## Custom iterable object
Iterable objects are used by `foreach` and `forrandom` loop directives. They provide the elements to iterate over and optionally they can also provide addtional data that loop's inner expression can use via variables. The plugin provides a variety of iterable objects by default but it also has support for custom iterable objects.

### Providers
Iterable object provider is a function that takes no arguments and returns a valid iterable object instance. They are stored in a globally accessible dictionary with case insensitive keys within `SLCommandScript.Core.Iterables.IterablesUtils` class. You can add new iterable object provider or replace an existing one by setting a dictionary entry with appropriate function.

```csharp
using SLCommandScript.Core.Iterables;

IterablesUtils.Providers["<your_iterable_name"] = () => new EnumIterable<MyEnum>(false);
```

You can also remove an iterable object provider by removing the corresponding entry from the dictionary.

```csharp
using SLCommandScript.Core.Iterables;

IterablesUtils.Providers.Remove("<your_iterable_name");
```

Your custom provider can return any object implementing `SLCommandScript.Core.Iterables.IIterable` interface. You can either create your own custom implementation or use one of available built-in implementations from `SLCommandScript.Core.Iterables` namespace.

> [!WARNING]
> Setting an iterable object provider to `null` or to a function that returns `null` will result in a script parsing error when a script tries to use it.

> [!TIP]
> `SLCommandScript.Core.Iterables.IterablesUtils` static class provides functions that can be handy when making new iterable object implementation.

### Built-in implementations
#### EmptyIterable
Special iterable object used to represent collections with no elements. It's recommended to use `EmptyIterable.Instance` to retrieve an instance instead of creating new objects.

#### EnumIterable
A generic interface implementation that can accept any `enum` type and iterate over its values. Can be configured to ignore `None` values if needed.

#### ListIterable
Most common interface implementation that can iterate over any `System.Collections.IEnumerable<T>` object. Requires a mapper function to retrieve variables from iterated objects.

#### SingleItemIterable
Simulates an iterable object with a single element. Requires a mapper function to retrieve variables from iterated object.

### IIterable members
```csharp
public bool IsAtEnd { get; }
```
Tells whether or not the end of the collection/iteration was reached.

```csharp
public int Count { get; }
```
Returns amount of contained elements.

```csharp
public bool LoadNext(IDictionary<string, string> targetVars);
```
Is responsible for performing next iteration step and loading new property values into provided dictionary.

#### Params
- `targetVars` Dictionary to insert properties into.

#### Return
Should return `true` when iteration can be continued and `false` otherwise.

```csharp
public void Randomize();
```
Should randomize contained elements.

```csharp
public void Randomize(int amount);
```
Should randomize contained elements and limit their amount.

#### Params
- `amount` Amount of random elements to select from iterable object, negative values disable the limit, zero disables randomization.

```csharp
public void Randomize(float amount);
```
Should randomize contained elements and limit their amount.

#### Params
- `amount` Percentage of random elements to select from iterable object, negative values disable the limit, zero disables randomization.

```csharp
public void Reset();
```
Should reset the iteration process.