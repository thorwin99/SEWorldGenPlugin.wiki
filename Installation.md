# Installation

## Singleplayer / Local

To install the plugin, download the .dll file [here](https://github.com/thorwin99/SEWorldGenPlugin/releases). There is also the [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2413918072) version, which doesn't require all these steps. Then go to your Space Engineers installation folder, by right clicking it in the Steam Library, clicking properties and then under local files, browse local files. You then want to create a new folder called 'Plugins' and copy the plugin dll into it. Now go back to Steam and into the properties of space engineers. You want to click Set launch options and add 

`-plugin "../Plugins/SEWorldGenPlugin.dll"` 

to it. With that, the game will be launched with the plugin installed. Please look into the troubleshooting section of this page, if it crashes on the first startup.

## Dedicated Server

**For some reason the dedicated server does not add plugins anymore which seems like a bug. It can potentially be solved by reinstalling your .Net runtime libraries**

For the dedicated server, you simply download the plugin .dll file and copy it to a location you like.
If you have the configuration manager open, go to the plugins tab, press add and add the plugin .dll.
If that does nothing, please go to ``%appdata%/SpaceEngineersDedicated/'`` and search for the ``SpaceEngineers-Dedicated.cfg`` and follow the same steps listed in the Torch Server section below, to add the plugin to the file. The dedicated server program needs to be closed for this.

After starting the server the first time, the plugin will generate a configuration file. You have to enable the plugin in the configuration file to use it. Please visit the [configuration](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Configuration) page for more information.

## Torch Server

For Torch it is different. You can either copy the configuration of a dedicated server, where you added the plugin into the Instance folder of your Torch server, or you can edit the ``SpaceEngineers-Dedicated.cfg`` file in the instance folder of torch and add 

`<string>Path/To/Plugin.dll</string>`

into the `<Plugins></Plugins>` section of the configuration file. NOTE: The path has to use `/` and not `\`, otherwise the configuration will always reset when starting the server and the plugin wont load. The Torch program and the server needs to be closed for it to apply. After adding the plugin, you would need to enable it per world as described in [Configuration](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Configuration)

To make things a bit easier, [here](https://youtu.be/rmV7DBuk_8E) is a video that shows the torch installation process for the plugin.

There is also an auto updating script you can use to start your torch server. This script starts the server and automatically updates the plugin.
[Script](https://github.com/thorwin99/SEWorldGenPlugin/blob/master/Scripts/StartTorchSEWGP.bat)

## Additional libraries

If you want patching enabled with the plugin, you can put the `0harmony.dll` file in the same folder as the plugin. This is not needed if you are using the PluginLoader.
The .dll file can currently be found [here](https://github.com/thorwin99/SEWorldGenPlugin/releases/latest).
If a new version is needed, this link will be updated.
After putting the .dll file in, patches must be enabled in the global config file.
Patches wont harm SE in any way, they just patch some bugs, that are otherwise impossible to fix.

# Troubleshooting

For troubleshooting please refer to the [Troubleshooting page](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Troubleshooting)