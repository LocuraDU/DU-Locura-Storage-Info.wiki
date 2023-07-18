:heavy_exclamation_mark: | The script has 3 different modes. 
:---: | :---

# Single HUB/Container - Single Screen/Sign
- Link Programming Board to Hub/Container then to Sign/Screen.
- Copy contents of "config.json" and right click on programming board > Advanced > Paste Lua configuration from clipboard.
- Edit Lua Parameters ([See Usage Wiki Page](https://github.com/LocuraDU/DU-Locura-Storage-Info/wiki/Usage))
- Turn on Screen & Activate Board. (v2.2+ will auto turn on any screens that are off.)

# Multi HUB/Container - Multi Screen/Sign
- Link Programming Board to Hub/Container then to Sign/Screen, then do the next set in that order. Link Hub, Then Screen for that hub. Do NOT link all hubs, then all screens it will not work. Hub,Screen,Hub,Screen.... and so on. 
- Copy contents of "config.json" and right click on programming board > Advanced > Paste Lua configuration from clipboard.
- Edit Lua Parameters ([See Usage Wiki Page](https://github.com/LocuraDU/DU-Locura-Storage-Info/wiki/Usage))
- Turn on Screen & Activate Board. (v2.2+ will auto turn on any screens that are off.)

# Single HUB/Container - Single Screen/Sign
- Link Programming Board to Hub/Container then link up to 5 screens.
- Copy contents of "config.json" and right click on programming board > Advanced > Paste Lua configuration from clipboard.
- Enable the "UseXScreens1Container" option on top of the LUA options menu.
- Edit the rest of the Lua Parameters ([See Usage Wiki Page](https://github.com/LocuraDU/DU-Locura-Storage-Info/wiki/Usage))
- Turn on Screen & Activate Board. (v2.2+ will auto turn on any screens that are off.)

A list of all in game item ID's : https://du-lua.dev/#/items
:heavy_exclamation_mark: | A list of all in game item ID's : https://du-lua.dev/#/items 
:---: | :---


# Install
- Link Programming Board to Hub/Container then to Sign/Screen.
- Copy contents of "config.json" and right click on programming board > Advanced > Paste Lua configuration from clipboard.
- Edit Lua Parameters ([See Usage Wiki Page](https://github.com/LocuraDU/DU-Locura-Storage-Info/wiki/Usage))
- Turn on Screen & Activate Board. (v2.2+ will auto turn on any screens that are off.)

A list of all in game item ID's : https://du-lua.dev/#/items

:heavy_exclamation_mark: | If you are hooking the script to "HUB's" that came from a blueprint you will need to uncheck "AutoContainer" mode as there is a bug on dynamic properties from HUBs that are placed from blueprints. It seems not related to Lua but to element dynamic property. I will share it to server guys - NQ-Ligo
:---: | :---

## v2.2+
 If you are updating to version 2.2+ from a past version, everything will work as intended. **HOWEVER** now you will be able to link up to 5 hubs/containers and 5 screens in "pairs" or "zones". This will allow you to show contents of 5 containers/hubs on 5 different screens with only one board. Each screen can be a different size, and each container can be a different size.

The script is now divided into "pairs" or "zones". Slots 1-2, 3-4, 5-6, 7-8, and 9/10. You cannot have a screen linked to slot 7 and slot 8. Those are in the same zone. Link HUB/Container first, then screen for each pair.

# Optional
Link relay to programming board, then link pressure tile or detector zone to relay. This will force a board update when standing on a pressure tile or in the detection zone. The script also does not need to abide by NQ's 30-second refresh rule, so it can be updated as many times as needed.
:heavy_exclamation_mark: | If you are using all 5 screens and containers/hubs this will no longer work. This is due to a slot restriction by NQ.
:---: | :---