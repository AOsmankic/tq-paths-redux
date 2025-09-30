# Paths Redux
I created this repo because the old mod Paths by [Noah](https://steamcommunity.com/profiles/76561197967244540) was no longer being updated. 
I will be doing minor updates to the mod and whatever I can do to fix the issues introduced with the DLCs and their patches. 


Please give support to the original mod creator, I've basically done nothing in comparison to them. 


There will be multiple branches. If they begin with dev/ they can be ignored. Those are what I'm testing with. Other branches should be self-explanatory.


# How to install the mod
First install the paths old mod. This can be done by subscribing to the mod in steam. Find where your mod is installed on your pc. It's usually in `SteamLibrary\steamapps\workshop\content\{SOME_NUMBER}\{ANOTHER_NUMBER}`. It may take some time to find. Then switch the branch to what you want and download the repo. 
The easiest way to download a repo is by pressing the code dropdown and then download zip. 

<img width="543" height="491" alt="image" src="https://github.com/user-attachments/assets/d07aea0b-c320-4da0-95fa-b041b775f4e9" />


Extract the PathsNew folder from the zip and place the file in the exact directory you found above. 

Once there, you should be able to lauch Titan Quest AE and select custom and PathsNew should be a choice as a map. 

Thats it. You can now go crazy. If you find any issues, please create an issue on this repo and I'll see what I can do to fix it. 


# How to edit the mod files?

I've included the raw db files, so you shouldn't have to extract the packaged file. 

## The ArtManager tool
The ArtManager tool lets you modify values in the mod. This tool should be installed with your TQ AE instance. 

Navigate to the folder that contains your TQ install (something like `SteamLibrary\steamapps\common\Titan Quest Anniversary Edition`) and execute `ArtManager`.

There will be some setup stuff. Keep the defaults, but take note of the working directory. 

Copy the PathsNew folder from this repo to your working directory's /CustomMaps directory (usually located in `C:\Users\{USER}\Documents\My Games\Titan Quest - Immortal Throne\Working\CustomMaps`). 
If you don't know how to download the PathsNew directory, follow the first few steps in the "How to install the mod" section. 

It might be usefull to rename PathsNew to something custom so you don't get your mods mixed up.

Now restart your `ArtManager` executable. If you press the `Mod` at the top, you should be able to press `select` and select the name of the folder you copied over (Either PathsNew or whatever you renamed it to). 

## Modifying Skills
Navigate to database on the side window. There you can press drop downs to find the file you want to edit. 

<img width="364" height="906" alt="image" src="https://github.com/user-attachments/assets/40492b8b-5f91-428e-81b8-de8f78fbc255" />

Say we want to increase the duration of the eruption spell. Navigate to database/records/skills/earth/shaman/ in `ArtManager` and select the eruption.dbr object in the main window. 
Double click the eruption.dbr object and a new window should open. 

<img width="498" height="452" alt="image" src="https://github.com/user-attachments/assets/3e859241-de1b-4ebe-bc59-9b907289fcea" />

In the new window, select Skill Config on the left, then double click skillActiveDuration object in the main panel. Then you can modify the value. Apply the change by pressing apply then ok. Then save the eruption.dbr file by going to file->save. 
You can then close the window. Now press the build menu on the top of `ArtManager` and press build. This will take some time.

Once its finsished building, copy the `C:\Users\{USER}\Documents\My Games\Titan Quest - Immortal Throne\Working\CustomMaps\{MOD_NAME}` folder into the paths original mod folder. 
See "How to install the mod" section and ignore the first part for more information on how to do this. 


