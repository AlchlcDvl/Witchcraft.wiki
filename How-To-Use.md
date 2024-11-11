# Witchcraft
Welcome to the documentation for the Witchcraft API! To begin with, it is highly recommended that you know how to code in c# and how to mod unity games, especially TOS2 (which this mod is made for). This wiki page documents every class in this library and the methods employed in each.

# Managers
This is the set of classes that help managed various things for modding needs. At the time of writing there are three manager classes. `AssetManager`, `LogManager` and `ModManager`.

## `AssetManager`
This class helps handle the assets that are contained within the mod that's using it. Currently it supports loading of the following file types: images (jpg and png), sounds (wav, mp3, ogg and raw), gifs, xmls (discussed later), text files (txt and log) and unity asset bundles (discussed later).

The `AssetManager` class contained the following properties:
__**Name**__: The name of the mod that contains the assets, purely for organisation purposes.
__**Core**__: The assembly of the mod that contains the assets, used to fetch required contained within the actual mod assembly (the .dll file generated for the mod)
__**BundleNames**__: As the property name suggests, an array of strings that contain the names of any asset bundles shipped by the mod.
__**AssetLogs**__: The `LogManager` attached to the mod, used mainly for debugging purposes when something goes wrong when loading an internal asset.
__**PostLoad**__: An optional method either named `UponAssetsLoaded` or marked with the attribute of the same name in the mod's main class, used to execute actions after all of the mod's assets are loaded by Witchcraft.
__**PostAllLoad**__: An optional method either named `UponAllAssetsLoaded` or marked with the attribute of the same name in the mod's main class, used to execute actions after all of the assets from each mod are loaded by Witchcraft.

Witchcraft will fetch and load all assets of all mods registered within it after Salem Mod Loader has loaded all of the mods. After which it will execute the `PostLoad` action property (which by default is a blank method that does nothing). After execution each action on an individual mod level, Witchcraft will then execute and event action that involves all mods at once.