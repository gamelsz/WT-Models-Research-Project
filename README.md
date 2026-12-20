# WTMRP War Thunder Models Research Project

## REPOSITORY HASN'T BEEN UPDATED FOR 2 YEARS NOW
**EVERY INFORMATION PROVIDED THERE MAY BE FALSE**
**IT IS NOT GOING TO BE UPDATED**

All knowledge about WT models methods you need!

~~REMEMBER, THIS PROJECT IS STILL UNDER DEVELOPMENT AND MAY CONTAIN NOT CONFIRMED, FALSE OR INCOMPLETE INFORMATIONS~~

REMEMBER, EXPORTING THE MODELS FROM GAME IS PROHIBITED AND I DO NOT ENCOURAGE ANYBODY TO DO THIS.

Credits to original creators of things mentioned here will be available at the end of this README.md file

This repository is simply a collection of knowledge about working around 3D models from War Thunder

# 1. File formats (TODO)

Most of vehicle models from WT are stored in:

```
C:\WarThunder\content\base\res
```

This rule apply to all vehicle types and maps but for now, we will focus on "Tanks" folder, because that's why this project was created.
Inside the "Tanks" folder of directory mentioned above, we got all vehicles present in game. They are inside .grp files.

.grp (Game Resource Pack) file is a specific file format that contains all 3D data about the vehicle. This type of file can be opened with 2 programs we will talk about later.
Inside .grp file there are files like:
- vehicle_name.dynmodel : simply just an 3D model of a vehicle, contains meshes and textures (VISIBLE IN CDK)
- vehicle_name.anim.anim : contain animations of a vehicle. Can be opened with Autodesk Maya.
- vehicle_name.animtree : animations
- vehicle_name.collision : nothing else to say, just an collision model of a vehicle (VISIBLE IN CDK)
- vehicle_name.physobj : contains physics data

Of course there are more files for each model, for example as xxx_dm which also are splitted into files mentioned above. For example damaged model (elements that get damaged visually during game) or xray model (visible in game as interior in damage camera)

.dxp (DDSx Pack) contain a textures compressed into DDSx file format. They can be easily exported from game files with a converter or from CDK software.
.blk (Block file) is a format file that can be edited without any special decompressing methods. These files contain things such as settings of game, or textures names switching. Used mostly by 2D modders.

# 2. Required software

Software you need:
- WarThunder CDK: The most important software is WarThunder CDK. It's public, and can be easily found in the Web [Download 26.07.2024 build](https://cdk.warthunder.com/WarThunderCDK_2024_07_24__17_35.exe). Remember to have WT installed from official site, in main hard drive catalogue! 
- Blender/3ds Max: any 3D software that is supported by Ninja Ripper File format (Plugin) and DMF + DPL file formats (Plugin). Blender (free) and 3ds Max(paid) are the most popular.

Tools to export 3D models:
- (EASY WAY) Ninja Ripper: Fan made software that can export 3D models from most of games. It can export 3D models from CDK. Require special Blender Plug-In installed.
- (HARD WAY) Dagor Asset Explorer: Fan made software that can dig into .grp files and export nearly everything from them.

# 3. Exporting via Ninja Ripper (Easy)
Follow the steps written below (tutorial for Blender version):
1. Download and install Ninja Ripper
2. Download and install Ninja Ripper Addon for Blender (or 3ds Max)
3. Run the Ninja Ripper and add "WarThunder\WarThunderCDK\assetviewer.cmd" as a working directory (CDK location in files)
4. Run the CDK from Ninja Ripper
5. Find a vehicle you want to export and open .dynmodel file in CDK
6. Change the FOV to 45 degrees
7. Go manually to a top view of a model
8. Click "PrtSc" key, and wait for the software to rip model (this may take up to 10 minutes, but usually it's way faster)
9. Open Blender and choose Ninja Ripper World Space as Import option. Go to directory where your rip files are stored (frame_0)
10. Wait for Blender to load all meshes (it may take few minutes). When everything is loaded, delete not necessary meshes on scene and start working with the vehicle.
11. Do scaling work and UV adjustment

This way isn't the best, but is enough if you simply want a models from game to 3D print or as a reference to model them yourself.

Now the hard part begins!

# 4. Setting up the "Dagor Asset Explorer" (Hard and illegal)
1. Download, install and add to PATH the Python (tested on 3.12.4)
2. Install Pyinstaller
3. Go to main DAE Tool directory and install requirements.txt
4. Go to main DAE Tool directory\src\dae and type ```pyinstaller -p "./gui;./util;./parse" -F __main__.py -n DagorAssetExplorer```
5. Download, install and add to PATH the GCC compiler (if you don't have one)
6. Go to main DAE Tool directory\src\intrinsics and type ```gcc -shared -Wall .\dae_intrinsics.c -o ..\bin\dae_intrinsics.dll```
7. Copy the .exe to main DAE Tool directory and run it

# 5. Exporting from game via Dagor Asset Explorer
Follow the steps written below (tutorial for Blender version):
1. Run the Explorer exe and add a location of your .grp file
2. Click on any part of model that you want to export and click export to DMF (recommended, contain full skeleton and splitted models) or .obj (only mesh)
3. Download and install "Dagor Asset Explorer Tools". It's a Blender plugin that will allow you to open DMF and DPL files
4. Simply import the files into editor.

# 6. Importing the models into CDK
TODO

# 7. Getting textures (LQ & HQ & FQ)
1. Run the WT CDK
2. Search for a vehicle you need ("tanks" folder)
3. Open the .dynmodel and open right tab of a editor
4. Choose quality LOD0 and click one by one on textures to export them.
5. Quality of textures depend on client version you have installed. I highly recommend downloading full client (~60GB) for good quality of textures with resonable space used.

# 8. WT Textures Explained
There are 3 main types of textures in game + one special.
- nation_name_c.dds : destroyed texture of a component. Alpha channel contain mask that are overlapped by special texture.
- nation_name_ao.dds : ambient oculussion texture. Since it's only lightmap, it doesn't need to be in same resolution as other textures.
- nation_name_n.dds : combined metallic map, normal map and roughness. R-roughness, G-OpenGL NM Green, B-metallic, Alpha-OpenGL NM Red.
- nation_camo.dds : overlaps the "xxx_c" texture by the white color.

# 9. File formats for dataminers 
TODO

# Original files:

[Dagor-Asset-Explorer](https://github.com/Gredwitch/Dagor-Asset-Explorer)

[Dagor-Asset-Explorer-Tools](https://github.com/Gredwitch/Dagor-Asset-Explorer-Tools)

[WT-Tools](https://github.com/klensy/wt-tools)

Credits:
Creator of WTMRP and guides: Xameel (gamelsz)

Creator of Dagor-Asset-Explorer and Dagor-Asset-Explorer-Tools: Gredwitch

Creator of base textures exporter (WT-Tools): klensy

Help with research: nvrbts (MuzTVForever)

Last updated: 02.08.2024
