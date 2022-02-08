# A brief guide to porting MW2 maps to MW3 <!-- omit in toc -->
> Written By: Mane#8288

## About this guide
This document aims to teach you, in the easiest and shortest way possible, about map porting. This guide will not include specific problems involved in map porting. This guide is nothing more than a compilation of experience gained through failure and experimentation, nothing taught here should be taken as objective or professional; you are free to use and mold what you learn here in your own way.

Special thanks to: Bubbles, Kingus, SpunKy, Brent, MrArevio, DoktorSAS, mikz and most specially, to the man who made all this possible, RektInator.

IMPORTANT NOTE: If you're going to try CoD4 porting, take into count that as of the release of this guide, GFX exporting from that game is broken when using the public version of ZoneTool.

If I made any mistakes during this guide, you have any questions or need help, don't hesitate to join our [Discord server](https://discord.gg/B6XStDDmBY).

## Table Of Contents <!-- omit in toc -->
- [About this guide](#about-this-guide)
- [Requirements](#requirements)
- [Downloading and setting up 'ZoneTool'](#downloading-and-setting-up-zonetool)
  - [Setting up folders](#setting-up-folders)
- [Dumping your map](#dumping-your-map)
  - [Preparing your folders](#preparing-your-folders)
  - [Additional Files](#additional-files)
- [Building your CSV and fastfile](#building-your-csv-and-fastfile)
- [Fastfile and images placement](#fastfile-and-images-placement)
  - [Loading in](#loading-in)
- [Adding FX](#adding-fx)
- [Adding loaded_sound](#adding-loaded_sound)
- [Getting a loadscreen](#getting-a-loadscreen)
- [Common Problems](#common-problems)
- [Conclusion](#conclusion)

## Requirements

Map porting requires patience, effort and time. But most importantly, committed people and a set of tools and files mentioned below:

* [RektInator's public version of 'ZoneTool'](https://github.com/ZoneTool/zonetool) (I suggest using [quaK's fork](https://github.com/Joelrau/zonetool))
* A fresh, non-altered/modified copy of Call of Duty 4: Modern Warfare
* A fresh, non-altered/modified copy of Call of Duty: Modern Warfare 2 (can be IW4x)
* A fresh, non-altered/modified copy of Call of Duty: Modern Warfare 3
* [Plutonium IW5 client](https://plutonium.pw) for Call of Duty: Modern Warfare 3
* Notepad++ (optional)
* WinRAR/7-Zip

In this brief guide, I'll explain the porting process between MW2 and MW3, which means I won't cover CoD4 porting here, as it'll make the document too long.

## Downloading and setting up 'ZoneTool'

As one of the most important requirements (if not the most) in this porting process, downloading 'ZoneTool' is a topic that must be covered. I will just provide download links to the binaries and source, as I won't cover the compiling process in this guide.

* You can download ZoneTool from [this link](https://github.com/ZoneTool/zonetool)
* You can download ZoneTool binaries from [this link](https://github.com/ZoneTool/zonetool-binaries)

Once downloaded and compiled, you'll be left with the binaries and a DLL, which you are going to set up the following way:

1. Copy the `zonetool.dll` and paste it into your MW3 folder along with the `zonetool_iw5.exe` binary (if you downloaded MW3 through Steam, your game folder should be in `C:\Program Files (x86)\Steam\steamapps\common\Call of Duty Modern Warfare 3`)

![img](https://i.imgur.com/RAuY5QD.png)

2. Copy the `zonetool.dll` and paste it into your MW2 folder along with the `zonetool_iw4.exe` binary.

![img](https://i.imgur.com/CbGYY5G.png)

### Setting up folders

After all that, you'll need to make 2 folders in MW3 files. These folders will be named `zonetool` and `zone_source`. 

Your game folder should look like this:

![img](https://i.imgur.com/H69AXPJ.png)

Now you’ve finished setting up ZoneTool, and you can start working on maps.

## Dumping your map

Once you’ve done everything mentioned above, you can start choosing your map and start working. 

Map porting works as following:

1. Execute `zonetool_iw4.exe` in your MW2 folder and wait for everything to load.
You’ll know it is ready to use when it says, `Waited x msec for asset 'none' of type 'weapon'.`
![img](https://i.imgur.com/AYOyRUc.png)

2. Now that you’re ready, proceed to type `dumpzone mp_yourmap` in the console. In my case, I will do Skidrow, so it should go as `dumpzone mp_nightshift`. Once the dumping process finishes, you’ll need to dump additional zones such as `patch_mp` and `common_mp`, as we’ll need some files from those zones.

3. After dumping everything, a new folder named `dump` will appear in your MW2 files. Open it, and inside you’ll find different folders with the names of the zones you’ve dumped. Go inside your map’s folder (in my case `mp_nightshift`) and copy everything inside of it except for `mp_yourmap.csv`. After copying, create a folder in `/zonetool` in your MW3 files with the name of your map. In my case, it'll be `mp_nightshift`, so I'll copy my dump files inside of `zonetool/mp_nightshift`.

### Preparing your folders

Now, we’ll start deleting some assets that may cause problems during the process:

* In XModel folder, search for every model with the prefix `head_` and delete it
* In XModel folder, search for every model with the prefix `viewhands_` and delete it
* In XModel folder, search for every model with the prefix `mp_body_` and delete it
* In XModel folder, search for `mil_tntbomb_mp.xme6` and delete it
* In XModel folder, search for `turret_minigun_mp.xme6` and delete it
* In materials folder, search for `ap_chrome_trim` and delete it
* In images folder, delete every asset that's not a reflection probe or lightmap image.

> **TIP:** Some of these assets may not appear in your folder, just don’t mind them; you’re better off without them.

Once you've gone through all these steps, you'll now need images from both games. For that, follow along:

1. Create a folder named `iw5_images` in your `/main` folder in your MW3 files.
2. Inside of `/zonetool`, create another folder just named `images`.
3. Extract all MW3 IWDs found in `/main` into `iw5_images`. There, you should store all MW3 .iwi files.
4. Extract all MW2 IWDs (from `iw_00` to `iw_23`) into `zonetool/images`. There, you should store all MW3 .iwi files. Zonetool will compare these and create a small image folder when you build your map.

### Additional Files

Now you’ll need some important files for map colour: `mp_yourmap.vision` and `mp_yourmap_fog.gsc`. These files we’ll get off some dumps we’ve made and others we’re going to make right after.

* Depending on the map you chose, you’ll find .vision files in either `common_mp` or `patch_mp` dumps in a folder named `vision` in your MW2 game folder. In my case, `mp_nightshift.vision` is in `MW2/dump/common_mp/vision/mp_nigthshift.vision`, so what I’ll do is copy the file and create a new folder named `vision` inside of `/zonetool` in MW3 and paste it there.

* Now, we're going to take another map's _fog.gsc and adapt it to ours. In this case, for `mp_nightshift`, what I’ll do, and you can do as well, is dump Bakaara from MW3 and get its _fog.gsc. So, I’ll open MW3’s ZoneTool (`zonetool_iw5.exe`) and type in `dumpzone mp_mogadishu`. Once it dumps, make sure to go to the generated `dump` folder, enter the `mp_mogadishu` folder and look for the _fog.gsc in `maps/createart`. As a final step, copy it and paste it in `zonetool/maps/createart` and change its name to `mp_yourmap_fog.gsc`, then open it and change the references inside to your map's.

> **TIP:** You can tweak the values inside of the _fog.gsc to make your map's colour more loyal to its MW2 version.  

## Building your CSV and fastfile

In this part of the guide, I will teach you how to make your .csv the way I learned it. You can also just take the CSV from your map dump in MW2 and paste it in `zone_source`, then proceed to build the fastfile (which will cause some issues that I won't cover in this guide).

For the method I use, start off making a new text file and saving it as .csv in `/zone_source`. Now, open that new .csv file follow along:

1. In the first line of the new file, type `map,true`

2. Search for every `d3dbsp` coincidence in `mp_yourmap.csv` (the one from the MW2 dump) and paste them below the first line of the new file.

3. As an additional, add `glass_map,maps/mp/mp_yourmap.d3dbsp` to avoid glass_map errors.

4. Search for every `rawfile,` coincidence in `mp_yourmap.csv` and paste them below d3dbsp references.

5. Below, add the references for .vision and _fog.gsc for your map. It should go like this: `rawfile,maps/createart/mp_yourmap_fog.gsc rawfile,vision/mp_yourmap.vision`

6. In the last line of your new file (below rawfiles), type `iterate,true`

Your new file should look like this:

![img](https://i.imgur.com/1mORUrs.png)

> **NOTE:** `material,compass_map_mp_nightshift` reference will add the minimap.

If you’ve saved the new .csv in `zone_source`, you should be ready to build. Open `zonetool_iw5.exe` once again and type `buildzone mp_yourmap`, this should start building your new MW3 compatible .ff. If an error is given during the process, make sure you followed the steps above correctly or look at this guide’s topic [Common problems](#common-problems).

Now, to test if your map works, type `loadzone mp_yourmap` or `verifyzone mp_yourmap` in ZoneTool. If an error is given during the process, make sure you followed the steps above correctly or look at this guide’s topic [Common problems](#common-problems).

## Fastfile and images placement

To know how to place your fastfile and images for your map to work, follow along:

1. Go to your MW3 folder and follow `zone/English` path. Then, look for `mp_yourmap.ff`, copy it and paste it in `%localappdata%\Plutonium\storage\iw5\zone`.

2. Go to your MW3 folder and follow `main/mp_yourmap`. Once there, right click on the `images` folder and `Add to archive`. Rename it to `mp_yourmap.iwd` and make sure the compiling method is '.zip' (.rar and others won't work).

3. Copy the output .iwd and paste it in `%localappdata%\Plutonium\storage\iw5\`

We will now need an .arena file to setup teams. For that:

1. Go to `/storage/iw5/mp` and copy any of the .arena files into the same folder.

2. Then, open it and edit its references to your map’s.

3. Now, play with the teams depending on your map. Allowed combinations in allieschar and axischar respectively are delta_multicam, opforce_air; and sas_urban, opforce henchmen as the most common. Then rename the file to 'mp_yourmap.arena'.

> **NOTE:** I recommend using the mp_test.arena as guide.

### Loading in

Now you can load your map in Plutonium. For that, start MW3 through Plutonium launcher and select Private match, then open Plutonium console and type `map mp_yourmap` and it should load you in.

## Adding FX

Adding FX is more like using brute force to get the map loading. Some FXs will load, some will not. Luckily, we’ve made a small list of FXs that won’t load. So, let’s start:

1. Go to your `mp_yourmap.csv` from the IW4x dump and Ctrl+A

2. Copy everything into a new file and sort it alphabetically ascending

3. Ctrl+F and look for every FX reference and copy all of them to your `mp_yourmap.csv` in `/zone_source`

4. Delete the following references from your zone_source CSV:

* fx,impacts/large_brick
* fx,impacts/large_brick_exit
* fx,impacts/small_brick
* fx,impacts/small_brick_exit
* fx,impacts/large_dirt
* fx,impacts/large_dirt_1
* fx,impacts/large_dirt_1_exit
* fx,impacts/small_dirt_1
* fx,impacts/small_dirt_1_exit
* fx,impacts/large_gravel
* fx,impacts/large_gravel_exit
* fx,impacts/small_gravel
* fx,impacts/large_plaster
* fx,impacts/large_plaster_1
* fx,impacts/large_plaster_1_exit
* fx,impacts/large_rock
* fx,impacts/large_rock_1
* fx,impacts/large_rock_1_exit

After deleting all these references, your fastfile should build just right. If there’s any other FX giving errors, ZoneTool/game will notify you; just delete it off your CSV and try again.

## Adding loaded_sound

For sounds, it’s just as easy as looking for every ‘footsteps’ reference in the dump .CSV and paste them 1 by 1 in your /zone_source .CSV. Ambient sounds like explosions, air conditioner sounds, etc. can also be added.

> **NOTE:** Before adding sounds, make sure to type `reference,true` at the start and `reference,false` at the end of the sound references like you did with `map,true` and `iterate,true`

![img](https://i.imgur.com/k4mJRZm.png)

## Getting a loadscreen

The final step of this guide is purely aesthetical, it won’t change your map in any way, but it’ll look cute when loading in. The process goes as following:

1. Open the MW2 ZoneTool and dump `mp_yourmap_load`, the command is `dumpzone`.
2. Look for the output dump folder and copy everything except the .csv file into your `/zonetool` in MW3.
3. Create a new text file, this will be your new .CSV, as if it was another map.
4. Open the dump mp_yourmap_load.csv and copy everything into the new text file.
5. Delete everything not containing the `image,`, `material,` and `rawfile,` headers in the new file you made.
6. Save it as `mp_yourmap_load.csv` in `/zone_source`
7. Open the MW3 ZoneTool and type `buildzone mp_yourmap_load` in console.
8. Find the output fastfile and paste it in `%localappdata%\Plutonium\storage\iw5\zone\`
9. Compile the image that is in `/main/mp_yourmap_load` in your MW3 folder using the same method taught before and paste it in `%localappdata%\Plutonium\storage\iw5\`.

Now, start your game and once you load your map you should see your beautiful loading screen when playing your ported map.

With this, you should now be done. Note that there are a lot more stuff to do when maps turn complex, as it is in Bailout. This guide is just a general view on the most important aspects in map porting. This process will be easier or harder depending on the map you try.

If you want to see how my Skidrow went out, just start a private match in IW5 and select Skidrow in the bonus maps. (;

## Common Problems

Problem: Material "x" is referencing more statebit entries than it has!  
Fix: Delete that material from the zonetool folder and try again

Problem: Could not load default asset '' for asset type 'glass_map'. Tried to load asset `maps/mp/mp_yourmap.d3dbsp`  
Fix: Check to make sure your map has a glassmap d3dbsp in maps/mp/ If it does, add `glass_map,maps/mp/mp_yourmap.d3dbsp` into your csv file. MW2 csv files have game_map_mp instead of glass_map

Problem: Invalid entity token 'x'  
Fix: Open the ents d3dbsp of the map and find anything that corresponds with that entity and delete that line

Problem: Couldn’t load image ‘x’  
Fix: Check if your IWD has the corresponding image. If it does, it means the error triggers because the image is corrupt; delete it.

Problem: Game crashes when walking through certain zones in the map  
Fix: Sometimes GSCs are the cause of this sudden crash. Open your `mp_yourmap_precache.gsc` from `/zonetool/maps/mp/` and delete the references for the GSCs you guess are causing the error (if it happened when looking at trees, delete trees GSCs references) from it. Then delete references of those rawfiles in your CSV.

> **NOTE:** Some of these are just temporary fixes, that have their correct way of getting rid of the issues, but I decided just to put it the easy way not to make this doc too long.

## Conclusion

This is all for this guide.  
This doc may get updated from time to time.  
If you have any questions, feel free to join our [Discord server](https://discord.gg/B6XStDDmBY).  
