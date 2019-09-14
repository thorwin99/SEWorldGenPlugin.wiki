# Welcome to the SEWorldGenPlugin wiki!

This is a plugin for the game Space Engineers, which allow the generation of random star systems upon world creation.
As it is not a mod, and therefor cant be put on the steam workshop, the installation is a bit trickier than usual.

## Installation

To install the plugin, download the .dll file. Then go to your Space Engineers installation folder, by right clicking it in the Steam Library, clicking properties and then under local files, browse local files. You then want to create a new folder called 'Plugins' and copy the plugin dll into it. Now go back to Steam and into the properties of space engineers. You want to click Set launch options and add 

`-plugin "../Plugins/SEWorldGenPlugin.dll"` 

to it. With that, the game will be launched with the plugin installed.

## Usage

The usage of the Plugin is currently really easy, but limited. Once you create any world, or load a world, it will generate a system based on all planets loaded with the world, which includes modded planets as well. It will also generate asteroid rings around planets, but also asteroid belts aroundthe center of the world. All planets and belts are generated on the x-y plane. Currently, if you don't want to have a system generated, you have to disable the plugin before launching space engineers. I will try to make that easier with a toggle in game. The generated Planets are larger than normal vanilla ones. A planet with 1g will be 240km large, while a planet with 5g 1200km.