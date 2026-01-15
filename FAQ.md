> [!TIP]\
> All file paths mentioned in this FAQ are relative to your game folder, e.g. `BepInEx/LogOutput.log` = `[game folder]/BepInEx/LogOutput.log`, where `[game folder]` is the path to the folder containing the game's executable (e.g. `Megastore Simulator Prologue.exe`).
> 
> Steam users can find this folder by right-clicking the game in their Steam library and selecting `Manage` -> `Browse local files`.

## What is this?

BepInEx is a general purpose framework for Unity modding. This is a BepInEx pack for Megastore Simulator, preconfigured and ready to use.

## It's not working!

**This pack doesn't make any noticeable changes in-game by itself.** This pack simply loads BepInEx mods, and it is up to _them_ to make changes to your game!

So, if you haven't yet actually installed any mods, BepInEx is probably working fine. You can verify this by checking the `LogOutput.log` file which should have been generated in your `BepInEx` folder.

If the `LogOutput.log` file is not being generated or updated when you run the game, the first thing to do is to reinstall the latest version of the pack, carefully following the instructions.

If BepInEx itself seems to be working, but you have installed mods for BepInEx which aren't working, please see the following sections:
- [BepInEx loads, but none of my mods are working!](#bepinex-loads-but-none-of-my-mods-are-working)
- [Some of my BepInEx plugins aren't working!](#some-of-my-bepinex-plugins-arent-working)

## BepInEx loads, but none of my mods are working!

First things first, make sure you actually installed the mods to the right place. Refer to the [Installing mods](https://github.com/toebeann/BepInEx.MegastoreSimulator#installing-mods) section of the [README](https://github.com/toebeann/BepInEx.MegastoreSimulator/blob/main/README.md#installing-mods) for details.

If _none_ of your mods are working, first try restarting your computer. Genuinely, sometimes things just go wonky with computers and a reboot will fix it.

Otherwise, see the section [Some of my BepInEx plugins aren't working!](#some-of-my-bepinex-plugins-arent-working).

## Some of my BepInEx plugins aren't working!

Issues with BepInEx plugins are usually going to be either an installation issue caused by a mod manager, some manner of [PEBCAK issue](https://en.wikipedia.org/wiki/User_error), or a bug with the plugin itself.

At the moment, the best you can do is reach out to the wider modding community for help. I recommend the [Modded Megastore Simulator discord server](https://discord.gg/9KrRZx7akG). Head to the `#general-support` channel, describe the problem you need help with, and upload your full log file (found at `BepInEx/LogOutput.log`) for the people there to look over. Make sure to be patient and polite, as these people are volunteering their free time to help you!

## I have a problem that isn't described above!

You could reach out to the wider modding community for help. I recommend the [Modded Megastore Simulator discord server](https://discord.gg/9KrRZx7akG). Head to the `#general-support` channel, describe the problem you need help with, and upload your full log file (found at `BepInEx/LogOutput.log`) for the people there to look over. Make sure to be patient and polite, as these people are volunteering their free time to help you!

Alternatively, feel free to post a comment on [the posts tab of this pack on Nexus Mods](https://www.nexusmods.com/megastoresimulator/mods/2/?tab=posts) describing your issue, and I'll try to help you out. But be forewarned: if you're just going to ask a question which could have been answered by [reading the instructions](https://github.com/toebeann/BepInEx.MegastoreSimulator#readme) or this FAQ, there's a good chance you'll get a snarky response.