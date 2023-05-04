Documentation by Kel and Catastrophe. Thank you Kel!

Implementing custom rooms is a job that requires two steps:
* Actually building the new rooms!
* Editing the config to include your new work.

Explaining the config changes first will also help explain how the mod works.

# Config Settings

All configs related to custom rooms are in the located in the common config. The name of this file will be dimdungeons-common-r174.toml (or whatever the latest version is) and it will be found in the same /config folder as the client config.

## Room Sets

This config has separate sections corresponding to the dungeon types. The two tiers of dungeons are referred to in the config as basic and advanced. These are defined with the [roomsTier1] and [roomsTier2] selectors. Each selector has a list of room types and the valid rooms that can spawn in them. (Which you will build with structure blocks.) The format is as follows:

`roomSelector = [[assetlocation:roomName1], [assetlocation:hardRoom1, assetlocation:hardRoom2], [assetlocation:loot1]]`

The config expects **a list of list items**. The room selected when spawning a new room will be somewhat randomized between the outer lists, then a random room from the inner list is selected. This is important for determining the weight or frequency of a room. For example consider these two similar looking examples:

Example A: 66% chance of entrance_1
`basicEntrances = [[dimdungeons:entrance_1, dimdungeons:entrance_1, dimdungeons:entrance_2]]`

Example B: 75% chance of entrance_1
`basicEntrances = [[dimdungeons:entrance_1], [dimdungeons:entrance_1, dimdungeons:entrance_2]]`

In Example A there is a single list with 3 items so the odds of any item being picked is 1/3. In Example B there are two lists. So first a coin is flipped to pick one of the lists, then a random item from the chosen list is picked.

Back to the room sets themselves. The selectors for the basic and advanced dungeons are:
 * basicEntrances: There is one of these at the start of each dungeon. These have special requirements which will be discussed later.
 * basicFourways: Connectors between 4 rooms.
 * basicThreeways: Connectors between 3 rooms.
 * basicHallways: Straight connectors between 2 rooms.
 * basicCorners: Corner connectors between 2 rooms.
 * basicEnds: Rooms that have no exits other than the way a player enters.
 * advanced (Entrances/Fourways/Threeways/Hallways/Corners/Ends): Same as above.
 * advancedLarge: a larger room that only spawns in advanced dungeons.

If you want your custom rooms to appear in the basic or advanced dungeons then you should add or remove rooms from the [roomsTier1] or [roomsTier2] selectors. Be mindful of how the rooms are weighted. Otherwise if you are making an entirely custom dungeon then you will want to make a new theme. (It is possible to completely customize the basic and advanced dungeons by replacing every default room too!)

## Enemy Sets

This section determines which enemies will spawn in a given tier of dungeon. (Theme enemy sets are declared with the section for that theme.) This works similar to the room sets except that it is just a single list. For example:

`basicEnemySet1 = ["minecraft:zombie", "minecraft:husk", "minecraft:drowned", "minecraft:spider"]`

Very simple. Each dungeon and theme has two enemy sets. By default the first enemy set is slower, easier enemies. While the second enemy set is harder enemies with ranged attacks. But you can change these to be whatever you want.

The enemies in Dimensional Dungeons are spawned with data blocks, similar to Shulkers in vanilla End Cities. Data blocks named "SummonEnemy1" and "SummonEnemy2" will be replaced with a random monster from the given list when the room is built.

There are also config settings to scale the HP and damage of any enemy spawned by this method. Be aware that scaling the damage doesn't quite work for every mob. Skeletons and Pillagers only deal damage based off their bows, and Blazes with extra damage will only have their melee attack boosted.

Finally there is one other important variable for the number of themes used.
`numberOfThemes = 3`
This variable is out of place in this section, sorry. But it is very important for knowing which themes are used and which are unused, since the config leaves room for up to 99 themes.

## Theme Sets

There are a maximum of 99 themes available which are pre-defined in the config file. Themes 4 through 99 are blank and are free for use by pack devs. If you want to replace an existing theme be aware that theme #2 (the desert) has hardcoded properties and will not behave like the others. It is recommended to only create new themes.

Translation strings for theme numbers beyond 4 can be added to Minecraft's lang files as usual.

The theme selectors are the same as the selectors from the tiered dungeons, just with different naming schemes. There is an additional variable to change, **themeDungeonSizeN**, where N is the theme number. This defines how many rooms the theme dungeon should generate, not including the entrance. So, a room size of 0 will just be a single entrance room. The dungeon will always generate an entrance, so one is always needed. (In fact, if there is no valid entrance for the dungeon to make, it will just not generate at all.)
 
**Changes made to the config require a full restart to take effect!**

**Changes made to a structure only require a /reload command to take effect!**

# Designing New Rooms

The dungeon logic makes several assumptions about the room structures that you must obey for your room to work correctly. First and foremost all rooms (except large rooms) must be exactly 16x16 blocks. (And they will be built chunk aligned.) It used to be required for the rooms to be exactly 13 blocks tall but now rooms can be any height as long as the doorways are 5 blocks up from the bottom. Many rooms are still 13 blocks tall.

If you are building a custom theme then you can be flexible about the doorway requirements as long as you are consistent with every room in your entire room set. Remember that rooms can be rotated.

## Generic Rules and the basic_template

The best way to convey the requirements of room building is through pictures and an example room. The base rooms provided by DimDungeons have an unused template room for exactly this purpose: **dimdungeons:basic_template**. It is recommended that you create a new superflat world and load this structure as your first step towards building new rooms.

To use KubeJS, the following file-path is required:
`.minecraft/kubejs/data/nameofpackage/nameofstruct.nbt -> nameofpackage:nameofstruct`

![image](https://user-images.githubusercontent.com/4514349/236085264-e36a445b-9392-4a85-becf-9135f465ba76.png)
_Template Room: Doors should remain where they are placed here, which is in the center of the chunk. To make other room shapes besides a 4-way intersection these doors can be walled off. The map on the roof is made out of red concrete and is visible if the player uses a vanilla blank map!_

## Entrance Rooms

Entrance rooms have the most specific requirements. First, there must be a return portal and it must be at a very specific position in the structure. This is to ensure there is a return portal available for the player so they do not get stuck in the dimension. The portal location is relative to the structure block location as seen in the image.