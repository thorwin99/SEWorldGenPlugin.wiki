The configuration file can be found in `%appdata%\SpaceEngineers\Storage` and is called `SEWorldGenPlugin.xml`. On a dedicated server it is located within the `Storage` folder of the server, and on a Torch server it is located in the `Storage` folder within the `Instance` folder. Editing the file after world creation will only change stuff, that impact asteroids, however not the definition of their rings. Every world contains a separate worldSettings.xml file in their storage folder, to store the world settings defined in the world creation screen or to allow per world settings.

The configuration has the following entries:

* `Enable` Can be true or false and determines, if the plugin should be used.

### GeneratorSettings

* `MinObjectsInSystem` Has to be greater than 0 and smaller than `MaxObjectsInSystem`. Determines the minimum amount of objects inside the system.

* `MaxObjectsInSystem` Has to be larger than `MinObjectsInSystem` and determines the maximum amount of objects in the system.

* `MinOrbitDistance` Greater than 0 and smaller than `MaxOrbitDistance`. Determines the minimum distance between the orbits of objects in metres

* `MaxOrbitDistance` Greater than `MinOrbitDistance` and determines the maximum distance between the orbits of two objects in metres.

* `AsteroidGenerator` The asteroid generator, the plugin uses. Can be `PLUGIN`, `VANILLA` or `BOTH`.

* `AsteroidDensity` The asteroid density of asteroid belts and asteroid rings. Has values 0 to 1, where 0 means no asteroids generated and 1 is the highest density possible. Only affects asteroid generation wit h asteroid generator `PLUGIN` or `BOTH`.

* `SemiRandomizedGeneration` Generates every planet at least once. There wont be duplicate planets until every one was generated once. It can, however, exceed the `MaxObjectsInSystem` property, when more planets are loaded with the world.

* `WorldSize` The world size the plugin uses to generate a system. No objects will be generated outside of it.

* `FirstPlanetCenter` If the first planet should spawn in the center of the map and not a round it.

* `UseVanillaPlanets` If the plugin should use vanilla planets. Default is true, can be set to false to create modded planet only worlds.

* `PlanetsOnlyOnce` If a planet can only be generated again, if all other planets have been generated at least once.

* `MoonsOnlyOnce` If a moon can only be generated again, if all other moons have been generated at least once.

### PlanetSettings

* `SizeMultiplier` Greater than 0. Multiplier of planet size in regards to vanilla planets, where 1g Surface gravitation equals 120km radius Planet.

* `PlanetSizeCap` The largest size a planet can be, in metres and must be greater than zero.

* `MoonProbability`Propability of moons to spawn around a planet, between 0 and 1.

* `ShowPlanetGPS` If Planets should get a GPS marker generated, at their location.

* `ShowMoonGPS` If Moons should get a GPS marker generated, at their location.

* `PlanetNameFormat` The name format for Planets. For more info look in the [Format section](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Configuration#name-formats-options)

* `MoonNameFormat` The name format for Moon. For more info look in the [Format section](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Configuration#name-formats-options)

* `BlacklistedPlanets` This is a list of all blacklisted planets. Those wont be used to generate the system. To add a new planet, just add a new entry `<string>id</string>`, where id is the subtype id of the planet, found in the .sbc file of the planet. A blacklist could look like this: 

```
<BlacklistedPlanets>
    <string>MoonTutorial</string>
    <string>Alien</string>
</BlacklistedPlanets>
```

* `MandatoryPlanets` This is a list of all mandatory planets. Those planets will always be generated if possible. That means, that modded planets on the list will only be generated, if they are loaded with the world. To add a new planet, just add a new entry `<string>id</string>`, where id is the subtype id of the planet, found in the .sbc file of the planet. A mandatory list could look like this: 

```
<MandatoryPlanets>
    <string>MoonTutorial</string>
    <string>Alien</string>
</MandatoryPlanets>
```

* `Moons` This is a list of all planets, that will only be generated as moons of other planets. If this list is not empty, only planets in this list will be generated as moons. To add a new planet, just add a new entry `<string>id</string>`, where id is the subtype id of the planet, found in the .sbc file of the planet. A list of moons could look like this: 

```
<Moons>
    <string>Moon</string>
    <string>Titan</string>
</Moons>
```

* `GasGiants` This is a list of all planets, that will be generated as Gas Giants. Every planet in this list will be double the size, then if it was not in the list. To add a new planet, just add a new entry `<string>id</string>`, where id is the subtype id of the planet, found in the .sbc file of the planet. A list of gas giants could look like this: 

```
<GasGiants>
    <string>GasGiant1</string>
    <string>GasGiant2</string>
</GasGiants>
```

### RingSettings

* `MinPlanetRingWidth` The minimum width of a ring around a planet in metres. Must be greater than zero

* `MaxPlanetRingWidth` The maximum width of a ring around a planet in metres. Must be greater than `MinPlanetRingWidth`

* `PlanetRingProbability` The probability an asteroid ring will spawn around a planet. Has to be between 0 and 1

### BeltSettings

The belt height values determine, in what range the height of a belt can be. The width is dependent on the height and cant be changed.

* `MinBeltHeight` The minimum height of a system belt in metres. Must be larger than zero.

* `MaxBeltHeight` The maximum height of a belt in metres, must be larger than `MinBeltHeight`

* `BeltProbability` The propability to spawn a belt every 6th planet, must be between 0 and 1.

* `ShowBeltGPS` If asteroid belts should get a gps marker generated in their orbit.

* `BeltNameFormat` The name format for Belt. For more info look in the [Format section](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Configuration#name-formats-options)

## Name formats options

The name formats can be any text, that can include some of the tags below. The table lists all available tags and for what objects they are available.
An example planet name format would be: Planet [ObjectNumber] - [ObjectId]
All tags have to be enclosed in [] brackets, so the plugin recognises them as such.
These naming options can only be set in the gloab configuration file and will affect all worlds with the plugin enabled.
You can not use the following symbols in the naming scheme: < > : " / \ | ? * [ ]

Option           |Planet|Moon|Belt|Description
-----------------|:----:|:--:|:--:|-----------
ObjectNumber     |X     |X   |X   |The place, the object is at in reference to the parent object. For planets and belts that would be the system, for moons the planet
ObjectNumberGreek|X     |X   |X   |The same as ObjectNumber, just as a greek letter
ObjectNumberRoman|X     |X   |X   |The same as ObjectNumber, just as a Roman number
ObjectLetterLower|X     |X   |X   |The same as object number, just as a lower case latin letter
ObjectLetterUpper|X     |X   |X   |The same as object number, just as an upper case latin letter
ObjectId         |X     |X   |    |The definition id of the object
MoonPlanetName   |      |X   |    |The parent planets name using its naming scheme

## Troubleshooting

* If your plugin world settings dont seem to apply, you may try to look into the template world folder of SE. It is located in the Content folder of the SE installation and named Customworlds. Go into the template you tried to use and if there is a Storage folder delete it. Sometimes, the plugin saves configs there, which is a bug, and causes SE to load that config file