# Options Added In v3.0
## UseXScreens1Container
 When you want to use the script for one hub/container but show multiple products in the hub/container on multiple screens. When enabled sctip LUA options work as normal by you placing the item IDs in the option fields for that screen.
- :green_square: Checked = True (Enable multi screen mode)
- :red_square: Unchecked = False (Disable multi screen mode)
# Options Added In v2.6
## Show B Total
 Will show or hide the total at the bottom right of screen
- :green_square: Checked = True (Will show total)
- :red_square: Unchecked = False (Will hide total)
# Options Added In v2.5
## AutoContainer 
 Auto look up container/hub size
- :green_square: Checked = True (Script will look up the container/hub max volume itself)
- :red_square: Unchecked = False (You manually input the container/hub size)
## ContSize
 If not using the AutoContainer feature place the container/hub max volume here.
# Options Added In v2.2
## Show Count
 This will show how many items are left in the container.

:white_check_mark: | Doesn't get restricted by NQ's 30-second refresh rule, and can be refreshed as many times as needed.
:---: | :---:

:heavy_exclamation_mark: | Cant be used with the "Show Value" setting.
:---: | :---:

:heavy_exclamation_mark: | Cant be used with mixed containers. Containers must have only one ID inside them.
:---: | :---:

- :green_square: Checked = True (Will show)
- :red_square: Unchecked = False (Will hide)
## Reverse RGB
 Reverses the RGB on the percent bar.
- :green_square: Checked = True (Green/Yellow/Orange/Red)
- :red_square: Unchecked = False (Red/Orange/Yellow/Green)
## Show Total
 Will show or hide the total amount of storage next to what's being used on the bottom right of the screen.
- :green_square: Checked = True (Will show)
- :red_square: Unchecked = False (Will hide)
# Options Added In v2.1
## Item ID
 Change the itemID based on the item you are keeping track of. A list of game ID's are found here (https://du-lua.dev/#/items). The itemID tells the script what icon, and name, to show on the screen. 
## Ore Value
 This lets you set the ore or object value that you want used to calculate the total value.
## Show Value
 This lets you choose to show, or not show the total value on the screen. 
- :green_square: Checked = True (Will hide)
- :red_square: Unchecked = False (Will show)
## Hide GitHub
 Hides the GitHub link on the right side of the screen line divider.
- :green_square: Checked = True (Will hide)
- :red_square: Unchecked = False (Will show)
## Hide Tier
 Hides the item tier that shows on the left of the header bar.
- :green_square: Checked = True (Will hide)
- :red_square: Unchecked = False (Will show)
# Options Added In v2.0
## Use Wallpaper
 If you want to use the background or not. 
- :green_square: Checked = True (will use background image)
- :red_square: Unchecked = False (will use background color)
## Wallpaper URL
This is for the background image URL. This URL will need to be a NQ URL. 
## Hide Screen Widget
Will show or hide the screen widget on the bottom right side. 
- :green_square: Checked = True (Will hide)
- :red_square: Unchecked = False (Will show)
## Hide JericoBar
This will hide the top header bar or the 'JericoBar" as I call it. I use a lot of his scripts also, so I like for my screens to match. 
- :green_square: Checked = True (Will show)
- :red_square: Unchecked = False (Will hide)
## Use "L" or "KL"
Will change the display you see on screen from say, 620000L to 620KL. 
- :green_square: Checked = True (Will show in "KL")
- :red_square: Unchecked = False (Will show in "L")
# Options Added In v1.1
## Background Color
This will change the background color. Must be in RGB format. Please note how the current color is formatted to get yours to work. Colors need to be followed by /255 and need to have the commas in the correct places. Example... `"15/255,24/255,29/255"`
# Options Added In v1.0+
## Material
 This has been changed in (v2.1+) to edit the text under the percentage bar. 