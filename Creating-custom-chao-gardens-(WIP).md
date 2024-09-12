# Introduction / Disclaimer
Chao garden modding works pretty similar to level mods, but there are a few important differences. Due to the special abilities of trees, warpzones, and things like water, many chao garden features are hard-coded. This means that when making a custom chao garden, for now, you do need to write some custom code to move objects around and to make certain things work. While the wiki currently doesn't have any code snippets available, you can still easily import a custom level over a chao garden, using the level_options file.

> Note: This section is WIP!! I'll fill it up with code snippets as soon as I can find some.

## Importing a custom level over a chao garden
There are two different ways you can import a custom level over a chao garden using My Level Mod.

### Option 1 (OLD): Using level IDs.

**Note: This option has been made obsolete by My Level Mod v4.5. For new instructions, please look at the README files included with My Level Mod.**

In your My Level Mod folder, in the "level_options.ini" file, there is a variable called "Level_Import_ID" where you put the numerical id of the level you want to port over, and the mod handles the rest. Since chao gardens don't have number ids however, they've been given new numbers counting up from the last level, whose id is 66: objLandTableBossLast1 (Biolizard final boss). Following the [list of level ids](https://github.com/X-Hax/SA2BModdingGuide/wiki/Levels), the first chao garden id is 67, which is the basic Chao Lobby (nothing unlocked). If at any time you get lost, you can always view the chao ids in the [My Level Mod code](https://github.com/J-N-R/My-Level-Mod/blob/master/Level%20Mod/IniReader.cpp#L369).

Example (Will import over Hero Garden):

![image](https://user-images.githubusercontent.com/80438344/215022374-30267bd3-46fd-4713-a021-0baabdb00002.png)

### Option 2: Manual import via level_options.ini
Inside of your My Level Mod folder, in the "level_options.ini" file, there's a variable called "Import_Level" where you can choose an exact landtable to replace, a source landtable you would like to use (optional), and a source texture pack you would like to use (optional).

> Note: By default, the My Level Mod will search for any SA2blvl and PAK file in your folder to use for the level import. If you specify a source sa2blvl file however and not the PAK file, it will assume your PAK file is named the same as your source sa2blvl file.

It is structured like this:
```
Import_Level=(landTable you would like to replace), (your sa2blvl file, optional), (your PAK file, optional)
```

Example (Will import over Hero Garden)):

![image](https://user-images.githubusercontent.com/80438344/215022521-6eb3b120-b2c0-470b-8ff7-ff60102c9f53.png)

or the simple way (Will automatically grab any sa2blvl file or PAK file):

![image](https://user-images.githubusercontent.com/80438344/215022577-46690241-f320-4f44-8972-f43396e9160e.png)

Please note that if you use this method, you won't gain any other functionality from the level_options, like simple death planes or spawn points. You can find a list of levels and their official landtable names [on the wiki](https://github.com/X-Hax/SA2BModdingGuide/wiki/Levels).