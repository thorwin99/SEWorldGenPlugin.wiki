# Usage in SE and on SE server

## In Space Engineers

After installing the plugin you will notice a new message at the bottom of the main menu, which indicates, that the plugin is loaded, and tells you, if every world gets generated with this plugin. If it is disabled by default, you can activate it per world. You will notice, the new option in the Custom world screen, aswell as the edit save screen. This option activates or deactivates the plugin for the world. Next to it is a button for more advanced generator options. When generating or loading an existing world, those settings get used to generate the system. Editing world settings wont generate you a new system, except none was generated before.

## In Dedicated Server

On Dedicated server the plugin will be enabled directly and therefore generate a system the first time you start a world. The world uses the global settings on generation, but creates a new local configuration file for the world, which you can alter.

# Plugin Contents

The Plugin can generate different objects for your star system. Those are Planets, moons, asteroid rings and asteroid belts.

## Planets

Planets are the main body of the star systems. They are generated at random "orbits" around the map center. A planet can have multiple moons and an asteroid ring around him. The amount of moons is dependent on the gravity of the planet.

## Moons

Moons will be spawned around planets and can never exceed the size of the planet, except for certain cases, where no possible moon exists, that would be smaller.

## Asteroid rings

Asteroid rings are simple rings around a planet. A planet can only contain one ring. They contain some of the asteroids that can spawn witht the plugin.

## Asteroid belts

Asteroid belts are massive constructs in the solar system consisting of many asteroids. They go all the way around the center of the map on the x-y plane of the map. The gps generated for the belts is only an indicator of how far away from the map center the belt is. 