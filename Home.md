# Welcome to the SEWorldGenPlugin wiki!

This is a plugin for the game Space Engineers, which adds random star system
generation to worlds aswell as some other neat features.

## Features

* Random star system generation based on parameters customizable on a per world basis

* Larger planet generation than vanilla Space engineers

* Asteroid objects such as asteroid rings, which come with a completely new asteroid generator,
which can replace the vanilla one or work together with it.

* Custom admin menu entries to modify the generated star system or spawn new planets or asteroid objects.

* Works on existing worlds, just load them with your world before generating it.

* Works on servers without needing the clients to have the plugin installed. Can however add streaming issues due to the large number of asteroids or planets generated.

* Modded planets are supported

## Installation and usage

Please go to the dedicated sections for the [installation](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Installation) and [usage](https://github.com/thorwin99/SEWorldGenPlugin/wiki/Usage)

## Important info for servers

This plugin is not really optimised for server usage. The planetary generation function will always work, however the custom asteroid generation
can cause problems, if you have high player counts on that server. It is possible to run the plugin on those servers, however it will be very performance
intensive, since it uses a slight hack to get asteroids to generate. You can see the details of the issue with large player counts and servers in the issues
[#109](https://github.com/thorwin99/SEWorldGenPlugin/issues/109) and [#80](https://github.com/thorwin99/SEWorldGenPlugin/issues/80). You can always disable the asteroid generation and use the vanilla one, if you only want to generate the planets and gps for them.