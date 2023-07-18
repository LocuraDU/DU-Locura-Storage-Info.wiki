:heavy_exclamation_mark: | The script has 3 different modes. Please choose the mode you will need to use and follow that modes install.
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

# Single HUB/Container - Multi Screen/Sign
- Link Programming Board to Hub/Container then link up to 5 screens.
- Copy contents of "config.json" and right click on programming board > Advanced > Paste Lua configuration from clipboard.
- Enable the "UseXScreens1Container" option on top of the LUA options menu.
- Edit the rest of the Lua Parameters ([See Usage Wiki Page](https://github.com/LocuraDU/DU-Locura-Storage-Info/wiki/Usage))
- Turn on Screen & Activate Board. (v2.2+ will auto turn on any screens that are off.)
- **Using this mode forces the script to use NQ's API 30 second update limit.** 

# Other Notes
:heavy_exclamation_mark: | A list of all in game item ID's : https://du-lua.dev/#/items 
:---: | :---

:heavy_exclamation_mark: | If you are hooking the script to "HUB's" that came from a blueprint you will need to uncheck "AutoContainer" mode as there is a bug on dynamic properties from HUBs that are placed from blueprints. It seems not related to Lua but to element dynamic property. I will share it to server guys - NQ-Ligo
:---: | :---

# Optional
Link relay to programming board, then link pressure tile or detector zone to relay. This will force a board update when standing on a pressure tile or in the detection zone. The script also does not need to abide by NQ's 30-second refresh rule (Unless using the UseXScreens1Container option), so it can be updated as many times as needed.
:heavy_exclamation_mark: | If you are using all 5 screens and containers/hubs this will no longer work. This is due to a slot restriction by NQ.
:---: | :---