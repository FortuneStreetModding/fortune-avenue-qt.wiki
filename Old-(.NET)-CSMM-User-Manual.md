## By Deflaktor

First of all, you need to open the Custom Street Map Manager under Tools -> Open CSMM.
![CSMM_Open.png](https://user-images.githubusercontent.com/4169014/95120181-71ea7880-074d-11eb-95ed-79b688b024fe.png)

# CSMM Main UI

When CSMM starts up, it is best to first open your Boom Street wbfs or iso file by clicking on "Set Input WBFS/ISO".

![CSMM_Main.png](https://user-images.githubusercontent.com/4169014/95120107-51bab980-074d-11eb-823f-2579e799ce70.png)

In the center you see the table of all standard maps of Boom Street. The first 18 maps are for the standard rules the latter 18 for the basic rules. The unused maps are not shown here unless you click on the checkbox "Show Unused" at the bottom of the ui.

Editting the values in the UI is not possible. If you want to modify a map you need to export the corresponding md file first (md = map descriptor). Then you edit the exported md file and import it back using Import md. 

# Map Descriptor

The map descriptor md file defines the data that is to be written into the WBFS/ISO file. It is also a markdown file at the same time and as such can easily be viewed within github. Check the map templates to see how such a markdown file is structured:
- [Template Map Good Egg Galaxy](https://github.com/FortuneStreetModding/CommunityMaps/tree/master/TemplateMap_Colony)
- [Template Map Colossus](https://github.com/FortuneStreetModding/CommunityMaps/tree/master/TemplateMap_Colossus)

The structure is as follows:
- The first heading is always the English name of the map. The section contents is the English description of the map.
- For the next headings the parser checks for certain keywords:
- If the heading contains the keywords Properties, Configuration or Localization then the table contained in that section is parsed as a key value map
- If the heading contains the keywords Background, Background Music or Venture Card then the table contained in that section is parsed as true/false list with the the string :o: denoting a true entry.

## Map Configuration

In this section of the map descriptor file the following properties need to be specified:

| Property | Description |
| ----- | --------- |
| Rules | This determines the rules under which this map will be played. It can either be `Standard` or `Easy`. |
| Theme | Which theme to use for this map. It can be either `Mario` or `Dragon Quest`. This affects visuals and music but has no effect on the actual game play. |

# FAQ

### Which file types can CSMM modify?


| Extension | File Type | Description |
| --------- | --------- | ----------- |
| dol | Game Binary Code | The dol file CSMM modifies around 10k bytes of data in the main.dol file. It relocates the map data tables, installs various ASM hacks (e.g. the Event Square, some bug fixes in the game, etc) and of course writes the data of the stages themselves. |
| frb | Map File | CSMM will add (and replace existing) .frb files in this directory. |
| csv | Localization File | The vanilla main.dol reuses the same description and names of the maps for both their easy and standard variants. CSMM allocates new messages so that it is possible to have different map names and descriptions in easy and standard mode. It will only modify the map name and description messages and leave the rest of the .csv file unmodified. That way, custom message edits will be preserved. |
| arc | Archive | The game_sequence files are archives which CSMM needs to unpack and then pack again in order to inject new map icons. This process takes up more time to patch and is only done if any of the to be injected maps contain any non-vanilla map icons. |
| tpl | Texture | CSMM will convert the provided map icons from .png to .tpl to insert them into the game. |
| brlyt | UI Layout File | The brlyt files are layout files which describe how a menu looks like. In the map selection screen one of these files describes how the map icons can look like and which textures they can take. As such, in order to insert new map icons into the game, CSMM has to modify these layout files. |
| brlan | UI Animation File | The brlan files are ui animation files which describe how a menu can animate. Even though there is no animation in the map icons, this file still needs to include the new textures for the new map icons in order to work properly. |

### Which fortune street files does CSMM modify?

| File | Modification Type |
| ---- | ----------------- |
| /sys/main.dol | Modify |
| /files/param/XXX.frb | Add/Replace |
| /files/localize/ui_message.&ast;.csv | Modify |
| /files/game/game_sequence.arc <br> /files/game/game_sequence_wifi.arc <br> /files/game/lang&ast;/game_sequence_&ast;.arc <br> /files/game/lang&ast;/game_sequence_wifi_&ast;.arc <br> | Unpack/Pack |
| /files/game/game_sequence.arc/arc/timg/ui_menu007_XXX.tpl <br> /files/game/game_sequence_wifi.arc/arc/timg/ui_menu007_XXX.tpl <br> /files/game/lang&ast;/game_sequence_&ast;.arc/arc/timg/ui_menu007_XXX.tpl <br> /files/game/lang&ast;/game_sequence_wifi_&ast;.arc/arc/timg/ui_menu007_XXX.tpl | Add/Replace |
| /files/game/game_sequence.arc/arc/blyt/ui_menu_19_00a.brlyt <br> /files/game/game_sequence_wifi.arc/arc/blyt/ui_menu_19_00a.brlyt <br> /files/game/lang&ast;/game_sequence_&ast;.arc/arc/blyt/ui_menu_19_00a.brlyt <br> /files/game/lang&ast;/game_sequence_wifi_&ast;.arc/arc/blyt/ui_menu_19_00a.brlyt | Modify |
| /files/game/game_sequence.arc/arc/anim/ui_menu_19_00a.brlan <br> /files/game/game_sequence_wifi.arc/arc/anim/ui_menu_19_00a.brlan <br> /files/game/lang&ast;/game_sequence_&ast;.arc/arc/anim/ui_menu_19_00a.brlan <br> /files/game/lang&ast;/game_sequence_wifi_&ast;.arc/arc/anim/ui_menu_19_00a.brlan | Modify |

### Which virtual addresses in the main.dol does CSMM modify?

Boom Street Addresses

| Boom Street Addresses | What                     | Files                     |  Description                               |
| --------------------- | ------------------------ | ------------------------- | ------------------------------------------ |
|   804363c8 - 80436a87 + Various addresses | MapDefaultSettingsTable  | defaulttargetamounttable.cpp, tourbankruptcylimittable.cpp, tourclearranktable.cpp, tourinitialcashtable.cpp, touropponentstable.cpp, tourinitialcashtable.cpp     | Completely relocated and all references to this table are adapted to the new location. Reused as free space, space left is nulled. |
|   80428e50 - 804298cf + Various addresses | MapDataTable             | backgroundtable.cpp, bgmidtable.cpp, bgsequencetable.cpp, designtypetable.cpp, frbmaptable.cpp, mapgalaxyparamtable.cpp, maporigintable.cpp, mapswitchparamtable.cpp, rulesettable.cpp, stagenameidtable.cpp      | Completely relocated and all references to this table are adapted to the new location. Reused as free space, space left is nulled. |
|   80410648 - 80411b9b + Various addresses | VentureCardTable         | venturecardtable.cpp      | Completely removed and used as free space. Instead, a bitpacked table is inserted into free space and all references to this table are adapted to the new location. ASM hack to decode the bitpacked tables is inserted. Reused as free space, space left is nulled. |
|   80436bc0 - 80436c07 + Various addresses | MapDescriptionTable      | mapdescriptiontable.cpp   | Completely relocated and expanded. All references to this table are adapted to the new location. ASM hack inserted to deal with the expansion. |
|   8047f5c0 - 8047f607 + Various addresses | MapIconTable             | mapicontable.cpp          | Completely relocated and expanded as needed. All references to this table are adapted to the new location. ASM hack inserted to deal with the expansion. |
|   80428978 - 80428e4f | MapDataStringTable       | maindol.cpp               | Completely removed and used as free space. |
|   8042bc78 - 8042c23f | Unused Costume Table 1   | maindol.cpp               | Completely removed and used as free space. |
|   8042dfc0 - 8042e22f | Unused Costume Table 2   | maindol.cpp               | Completely removed and used as free space. |
|   8042ef30 - 8042f7ef | Unused Costume Table 3   | maindol.cpp               | Completely removed and used as free space. |
|   801f8520 - 801f94bb | Unused MapSelectScene_E3 | maindol.cpp               | Completely removed and used as free space. |
|   801ed6a8 - 801edab7 | Unused WorldMenuScene    | maindol.cpp               | Completely removed and used as free space. |
|   801edad4 - 801ee71f | Unused FreePlayScene     | maindol.cpp               | Completely removed and used as free space. |
|   801fce28 - 801ff777 | Unused SelectMapUI       | maindol.cpp               | Completely removed and used as free space. |
|   Various addresses   | Map Expansion            | mapsetzoneorder.cpp       | Inserted several subroutines into free space and injected hooks at various locations to enable additional map slots. |
|   Various addresses   | EventSquare              | eventsquare.cpp           | Inserted several subroutines into free space and injected hooks at various locations. |
|   Various addresses   | PracticeBoard            | practiceboard.cpp         | Change the easy mode and standard mode practice boards. Two locations changed. |
|   Free Space          | InternalNameTable        | internalnametable.cpp     | Inserted data for the internal name of the maps to be used as the filenames for the exported md files. No ingame relevance. |
|   Various addresses   | Map defines Rules ASM    | rulesettable.cpp          | ASM hacks so that the map defines which rules to use (standard or easy) instead of the menu. Also makes it possible to select vacant lots in easy mode menu. |

### What is affected by which theme is choosen?

| Mario | Dragon Quest |
| ----- | --------- |
| Warp Pipes | Warp Swirls |
| Doors | Portals |

# Cache

When opening an input WBFS/ISO file, CSMM will extract its contents and you can see a new folder residing in the same directory as Fortune Avenue. The name of the folder will be the same as the WBFS/ISO you selected. This cache will be kept and reused by CSMM for the case that the same WBFS/ISO will be patched again. 