CMT comes with an extensive API to integrate other plugins within CommandTimer

**This documentation is still in progress and far from done. If you need help, [ask help on the Discord server](https://discord.gg/XwhADXRpzX)**

## Creating an extension

Extensions always start with one simple class which needs to extend `ConditionExtension`. This will be the base for your extension and the place where all the conditions will be registered.

You will see that a few fields need to be defined:

- `conditionGroupName`: This is basically the name for your extension, try to find something unique that won't conflict with someone else
- `description`: This is a simple description of the extension. Each entry in the array represents a line in the CommandTimer GUI
- `author`: This is your name. Separate with comma's if there are multiple authors (e.g. `PlayBossWar, Vertex`)
- `version`: This is the current version of your extension
- `rules`: There are your conditions, more on this later

## Interacting with the core API

Directly interacting with the core of CommandTimer is not very common but can be used to create interesting behavior. The recommended way remains using extensions.

A full documentation about this is not available yet, but you should be able to get the CommandTimer instance with:

```java
CommandTimerPlugin cmtInstance = Bukkit.getServer().getServicesManager().load(CommandTimerPlugin.class)
```

Don't forget to add CommandTimer as a dependency in your `plugin.yml` to prevent your plugin from loading before CommandTimer does

## Interacting with the core API in an extension

Interacting with the core API and using the extension is not possible in the same way you can with a plugin. You can however use `getCommandTimerPlugin()` (available in `ConditionExtension`) to get the current CommandTimer instance and start from there.