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
Should cleanup resources and disable all language pipeline and scripts features.
