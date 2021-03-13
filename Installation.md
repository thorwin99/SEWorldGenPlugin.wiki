# Installation

## Singleplayer / Local

To install the plugin, download the .dll file [here](https://github.com/thorwin99/SEWorldGenPlugin/releases). Then go to your Space Engineers installation folder, by right clicking it in the Steam Library, clicking properties and then under local files, browse local files. You then want to create a new folder called 'Plugins' and copy the plugin dll into it. Now go back to Steam and into the properties of space engineers. You want to click Set launch options and add 

`-plugin "../Plugins/SEWorldGenPlugin.dll"` 

to it. With that, the game will be launched with the plugin installed. Please look into the troubleshooting section of this page, if it crashes on the first startup.

## Dedicated Server

**For some reason the dedicated server does not add plugins anymore which seems like a bug.**

For the dedicated server, you simply download the plugin .dll file and copy it to a location you like.
If you have the configuration manager open, go to the plugins tab, press add and add the plugin .dll.
If that does nothing, please go to ``%appdata%/SpaceEngineersDedicated/'`` and search for the ``SpaceEngineers-Dedicated.cfg`` and follow the same steps listed in the Torch Server section below, to add the plugin to the file. The dedicated server program needs to be closed for this.

After starting the server the first time, the plugin will generate a configuration file. You have to enable the plugin in the configuration file to use it. Please visit the [configuration](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Configuration) page for more information.

## Torch Server

For Torch it is different. You can either copy the configuration of a dedicated server, where you added the plugin into the Instance folder of your Torch server, or you can edit the ``SpaceEngineers-Dedicated.cfg`` file in the instance folder of torch and add 

`<string>Path\To\Plugin.dll</string>`

into the `<Plugins></Plugins>` section of the configuration file. The Torch program and the server needs to be closed for it to apply. After adding the plugin, you would need to enable it per world as described in [Configuration](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Configuration)

# Troubleshooting

## Crash on startup

Some people encounter an issue on startup, that the game crashes, when this plugin is loaded. A fix for that is to right click the .dll and go into properties, and there unblock it. The field for that is at the bottom of the properties window.

## Crash due to full ram

This is probably caused by a memory leak that is present in space engineers, where it does not clean up voxel storage, that was closed or deleted. It only happens, because the plugin uses a much higher density for asteroid rings and fields by default. However, you can set the density in the configuration or in the world settings of the plugin.