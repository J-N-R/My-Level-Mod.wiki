# Introduction
Welcome to the My Level Mod wiki! Here you can find guides on how to use the My Level Mod to import your level, as well as add textures, splines, enemies, etc. Note that this wiki will only go over how to interface with the tool, and if you would like to learn more about how to make textures, splines, and more, please visit the [official Sonic Adventure 2 Modding wiki](https://github.com/X-Hax/SA2BModdingGuide/wiki).

# Getting Started
To start using My Level Mod, [download the latest version](https://github.com/J-N-R/My-Level-Mod/releases), extract it, and drop it into your Sonic Adventure 2 mods folder. Once that's done, you'll have an empty template to work with for your custom level- and if you'd like to customize it further, you can rename the "My Level Mod" folder, and edit the mod.ini file to better suit your mod.

After you've customized your mod, drag and drop your level files anywhere into your mod folder. This is included, but not limited to:
* An sa2blvl file.
* A PAK file.

If you do not have these files, please visit the [Sonic Adventure 2 basic level modding tutorial](https://github.com/X-Hax/SA2BModdingGuide/wiki/Basic-Level-Modding) to see how you can create them. Please note, **without these files, the game will crash.**

# File Structure
By default, My Level Mod automatically moves most files into the correct place, but it's a good idea to get familiar with how the file structure of your mod will look like.

**The root mod folder**:

![Root folder structure](https://user-images.githubusercontent.com/80438344/202893071-12e16121-ca42-459d-842c-bf8e302552c6.png)

Here is where you can find mod-specific settings and info. A few important files are here:
* The DLL file, where the code for the mod lives.
* The mod.ini file, where you can control your mod's name, description, and more.
* The level_options.ini file, where you can control My Level Mod specific features.
* The gd_PC folder, where a majority of game assets are stored.

<br>

**The gd_PC folder** (contents may change in the future):

![gd_PC folder structure](https://user-images.githubusercontent.com/80438344/202893278-a79a7954-5323-4332-a406-2b6df67328f2.png)

Here is where game assets are stored, and then imported into the game. These files are:
* An sa2blvl file, which represents a Sonic Adventure 2 level.
* Two SET files, which represent the enemies in your level (the game will crash without these).
* Optional Spline file(s), which can add rails or scripted loops to your level. (Can also be in a "Paths" folder)
* The PRS folder, where textures are stored.

<br>

**The PRS folder**:

![PRS folder structure](https://user-images.githubusercontent.com/80438344/202893365-ffecf37d-fc15-47f7-80ba-0ea954ecde05.png)

This folder mostly just stores PAK files, which act as texture paks for your levels.

<br>

### File structure for multiple levels:
If you would like to import multiple levels, all you need to do is add additional sa2blvl files and texture pak files. Depending on which level you're
importing over, you may need to duplicate some of the SET files and manually rename them to match your desired level ID to avoid crashes. To use these additional files, check out the level options breakdown a little further down this page.

## Level Options
The 'level_options.ini' file is home to optional features My Level Mod can add to your level, and is also the host to important settings such as what level you would like to import over. Here is a breakdown of all of the currently available options:
* Level_Import_ID=(number):
   * The ID of the level you would like to import over.

   * Default is 13 for city escape, and you can find level ids [here](https://github.com/X-Hax/SA2BModdingGuide/wiki/Levels).

   * Any level ID that's over 66 will correspond to a chao garden. Find the garden you would like to import over by visiting the link above, and start counting from objLandTableLobby000 = ID 67.

<br>

* Import_Level=(string, string (optional), string (optional)):
   * A more manual method to importing a level.

   * **First string given is the landtable you would like to import over.**
      * If only the first string is given, the mod will try to use files named after the land table.

      * Example: Import_Level=objLandTable0013 (expects objLandTable0013.sa2blvl and objLandTable0013.pak)

   * **Second string given is the sa2blvl file you would like to use.**
      * If only the second string is given, the mod will try to use files named after the sa2blvl file.

      * Example: Import_Level=objLandTable0013,RockyMountain.sa2blvl (expects RockyMountain.pak)

   * **Third string given is the texture pak file you would like to use.**
      * Example: Import_Level=objLandTable0013,RockyMountain.sa2blvl,Mountain.pak

   * File extensions are optional, and you can put spaces between commas if you'd like.

<br>

* Spawn_Coorinates=(number, number, number):
   * The x, y, and z coordinates your character will spawn at.

   * Only supports levels imported by Level_Import_ID.

<br>

* Victory_Coordinates=(number, number, number)
   * The x, y, and z coordinates your character will do their victory pose at.

   * Only supports levels imported by Level_Import_ID.

<br>

* Simple_Death_Plane=(number, or gibberish for OFF)
   * Kills Sonic automatically once he goes under a certain y-level.

   * Only supports levels imported by Level_Import_ID.

<br>

## Debugging
While the mod is very automated, sometimes something can go wrong! If the game crashes, make sure that your file structure is good, the level file you created isn't corrupted, and your texture pak file exists.

My Level Mod automatically prints out debug information every time you run the mod, so if you would like to debug your mod, simply go to the debug menu in the SA2 Mod Loader and enable "File" in the debug section.

![SA2 Mod loader debug section](https://user-images.githubusercontent.com/80438344/202894390-df101214-46f5-47c2-aa27-7ed0015feff1.png)

Debug logs will automatically be saved in a file called "SA2ModLoader.txt" in your mods folder.

If all else fails, feel free to ask around at the [Sonic Adventure X-Hax discord](https://discord.gg/gqJCF47).
