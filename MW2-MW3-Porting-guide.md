# MW2 - MW3 Map Porting. 

## Note:


* This document aims to teach you, in the easiest and shortest way possible, about map porting. This guide will not include specific problems involved in map porting. This guide is nothing more than a compilation of experience gained through failure and experimentation, nothing taught here should be taken as objective or professional; you are free to use and mould what you learn here in your own way.

# Index


* 1.1 Requirements
* 2.1 Downloading and setting up ‘ZoneTool’
* 3.1 Dumping your map and preparing your folders
* 4.1 Building your CSV and fastfile
* 5.1 Fastfile and images placement
* 6.1 Adding XModels
* 6.2 Adding FX
* 6.3 Adding loaded_sounds
* 6.4 Adding radar
* 7.1 Getting a loadscreen
* 8.1 Common problems

# **1.1 Requirements**

Map porting requires patience, effort and time. But most 
importantly, committed people and a set of tools and files 
mentioned below:

* RektInator’s public version of ‘ZoneTool’
* A fresh, non-altered/modified copy of Call of Duty 4: Modern 
Warfare
* A fresh, non-altered/modified copy of Call of Duty: Modern 
Warfare 2 (can be IW4x)
* A fresh, non-altered/modified copy of Call of Duty: Modern 
Warfare 3 
* PlutoniumIW5 client for Call of Duty: Modern Warfare 3
* Notepad++ (optional)
* WinRAR, 7-Zip

>*In this brief guide, I’ll explain the porting process between MW2 and 
MW3, which means I won’t cover CoD4 porting here, as it’ll make 
the document too long.*
# **2.1 Downloading and setting up ‘ZoneTool’**
&nbsp;
As one of the most important requirements (if not the most) in this 
porting process, downloading ‘ZoneTool’ is a topic that must be 
covered. I will just provide download links to the binaries and 
source, as I won’t cover the compiling process in this guide.


* You can download ZoneTool from the link below: 
  https://github.com/ZoneTool/zonetool

* You can download ZoneTool binaries from the link below:
   https://github.com/ZoneTool/zonetool-binaries

Once downloaded and compiled, you’ll be left with the binaries and 
a DLL, which you are going to set up the following way:

1. Copy the zonetool.dll and paste it into your MW3 folder along 
with the zonetool_iw5.exe binary (if you downloaded MW3 
through Steam, your game folder should be in C:\Program Files 
(x86)\Steam\steamapps\common\Call of Duty Modern 
Warfare 3)

2. Copy the zonetool.dll and paste it into your MW2 folder along with the zonetool_iw4.exe binary.
&nbsp;
## Setting up folders
After all that, you’ll need to make 2 folders in MW3 files. These 
folders will be named ‘zonetool’ and ‘zone_source’. Your game 
folder should look like this:

![fd8b4353-e8a5-4ba8-9288-9db4b5e4a6a7-image.png](/assets/uploads/files/1644252797047-fd8b4353-e8a5-4ba8-9288-9db4b5e4a6a7-image.png)

Now you’ve finished setting up ZoneTool, and you can start working
on maps.
&nbsp;
#  **3.1 Dumping your map**

Once you’ve done everything mentioned above, you can start choosing your map and start working. Map porting works as following:


1. Execute zonetool_iw4.exe in your MW2 folder and wait for everything to load. You’ll know it is ready to use when it says, “Waited x msec for asset 'none' of type 'weapon'.”

2. Now that you’re ready, proceed to type “dumpzone
mp_yourmap” in the console. In my case, I will do Skidrow, so it should go as “dumpzone mp_nightshift”. Once the dumping process finishes, you’ll need to dump additional zones such as ‘patch_mp’ and ‘common_mp’, as we’ll need some files from those zones.

3. After dumping everything, a new folder named ‘dump’ will appear in your MW2 files. Open it, and inside you’ll find different folders with the names of the zones you’ve dumped. Go inside your map’s folder (in my case ‘mp_nightshift’) and copy everything inside of it except for mp_yourmap.csv. After copying, paste everything you copied into the ‘zonetool’ folder you made inside of MW3 files.
