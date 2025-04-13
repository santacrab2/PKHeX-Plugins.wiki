# FAQ 
### **Do I need CFW?**  
Yes, CFW is required for any save editing or live editing.

### **Do I need to open the game for LiveHeX?**  
Yes.

### **Do I need a Switch for LiveHeX?**  
Yes, LiveHeX is not made for emulators.

### **Should I use the stable builds or the bleeding edge builds?**  
Stable builds are recommended for most users. Bleeding edge builds are only for experienced users who want to test the latest commits and are able to troubleshoot errors.

# Troubleshooting
### **PKHeX doesn't open after installing the plugins, or PKHeX opens but the icon is not blue.**  
Make sure your folder is in a location where you have access (not OneDrive or any system folder). The version of the plugins must be the same date as the PKHeX release version. Older versions of PKHeX can be downoaded from "See Changelog" on the [PKHeX download page](https://projectpokemon.org/home/files/file/1-pkhex). Go back to [basic installation of PKHeX-Plugins](https://github.com/santacrab2/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins) if you do not know how to install.

### **I have to open and close PKHeX multiple times to get the plugins to load.**  
Go into `PKHeX > Options > Settings` and change `Startup > PluginLoadMethod` to `LoadFile`.  
![image](https://user-images.githubusercontent.com/30205550/227679187-44d5fc42-7ae5-4f10-87d4-89d769d63a1f.png)

### **"Legalize Active Pokémon" is not working.**  
Auto-Legality Mod does not create legal sets for you; it takes the bare minimum information from a Showdown set and adds extra game data to make the Pokémon legal in game. This means that you must ensure that the Pokémon you are trying to legalize has appropriate basic information. Recommendation is to start with Import Showdown Set first by following the [Getting Started with Auto-Legality Mod](https://github.com/santacrab2/PKHeX-Plugins/wiki/Getting-Started-with-Auto-Legality-Mod) page.

### **When I try to legalize a shiny Pokémon in Gen 3-4, it is changing the SID.**
Your Pokémon likely has specific PIDIV requirements. Refer to the section on [Generating](https://github.com/santacrab2/PKHeX-Plugins/wiki/How-does-Auto-Legality-Mod-(ALM)-work%3F#generating) to learn how this works.

### **When I try to legalize a Pokémon in Gen 3, 4, 8, or 9, it is not giving me the IVs I requested.**  
Same as above. Your Pokémon likely has specific PIDIV requirements. Refer to the section on [Generating](https://github.com/santacrab2/PKHeX-Plugins/wiki/How-does-Auto-Legality-Mod-(ALM)-work%3F#generating) to learn how this works.

### **PKHeX-Plugins is telling me that my usb-botbase or sys-botbase is an incompatible version.**  
![image](https://user-images.githubusercontent.com/30205550/233807796-acb0728a-7f18-446d-bee0-0be4aa6e40e4.png)  
You need to follow the link to download a compatible version (usually the latest), install it, and reboot your Switch.

### **PKHeX-Plugins is telling me that the detected game does not match the current save file. (The top of the window says "Forced" for the game version.)**  
![sav-version](https://github.com/architdate/PKHeX-Plugins/assets/61223145/58744248-1ed9-4f1c-9019-1fc403b48984)<br>
This happens if you are running the plugins from the wrong blank save (e.g. trying to connect to BDSP from a SWSH save). From the main PKHeX menu, go to `Options > Settings` and change the blank save version to match the game you are connecting to.

### **PKHeX-Plugins is telling me that the detected game version is not supported.**  
![image](https://user-images.githubusercontent.com/30205550/233807750-41d77bcf-1301-4527-8b6f-c861a7e944cf.png)  
Example of an error when connecting to LGPE on version 1.0.0, which is unsupported.  

- If the latest version of the game is supported, and you are not on the latest version of the game, you need to update your game. Close the game and press `+` while hovered over the icon, then select `Software Update`.
    * For example, you are on Scarlet version 1.0.0 and PKHeX-Plugins only supports 1.0.1 onward.
- If the latest version is not supported, be patient and wait for the program to be updated to support it.
    * For example, you are on Scarlet version 1.3.0 and PKHeX-Plugins only supports up to 1.2.0. In this case, the plugins need to be updated to support 1.3.0.

### **PKHeX-Plugins is telling me that the plugins version does not match the PKHeX version.**  
![image](https://user-images.githubusercontent.com/30205550/233808360-755ae697-f49f-4ccd-8536-4b1f25e12cc7.png)  
As it says, you are running mismatched plugins. Please see the [Installation Guide](https://github.com/santacrab2/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins#manual-installation-or-installing-older-releases) to learn how to match the version number with PKHeX's release number. If there is no matching version for the latest PKHeX, either use an older version of PKHeX or wait for an update to PKHeX-Plugins.

### **PKHeX-Plugins is telling me that a possible RAM shift is detected.**  
![image](https://user-images.githubusercontent.com/61223145/243430025-13b133bd-ee7a-4bb9-a8d4-4040e0eaf036.png)
- On Switch, this means your RAM is displaced due to cheats, mods, or programs like CaptureSight and Tesla. This is usually because of Edizon's cheat engine (even if no cheats are loaded), Tesla, Capturesight, or layeredFS / game mods. It is suggested that you remove these programs and reboot if you are still having problems, but you can temporarily disable all Atmosphère cheats by holding L while booting up the game.
- A quick fix for extra things running on your Switch that are interfering is to remove everything from the `atmosphere/contents` folder except for sys-botbase (and ldn_mitm for SWSH), and reboot to see if it works. Then add things back until it breaks.
- Also read the FAQ regarding [red boxes or Poké Ball icons](https://github.com/santacrab2/PKHeX-Plugins/wiki/FAQ-and-Troubleshooting/#i-am-seeing-red-boxes-or-pok%C3%A9-ball-icons-when-i-connect-with-livehex).

### **I am seeing red boxes or Poké Ball icons when I connect with LiveHex.**  
![image](https://github.com/architdate/PKHeX-Plugins/assets/30205550/7715e9b7-85a0-47aa-8288-14523a5bc02c)  
- Please check first that the game you have PKHeX set to matches the one you are trying to connect to. This should be displayed at the top of PKHeX's header. You should have gotten a warning if the game or version does not match.
- On 3DS, this may simply be because NTR is sluggish. Change the box back and forth until the problem resolves.

### **I am getting an error about "An item with the same key has already been added".**  
![image](https://github.com/architdate/PKHeX-Plugins/assets/30205550/41762bcf-6ea3-4cfa-95a9-3e29abdbbeae)  
This is the same problem as the one above for red boxes and Poké Ball icons, and tends to happen with BDSP. Follow those instructions.

### **I see completely blank boxes and I know they are not blank.**  
- This can be due to the same problem as what causes red boxes, but can additionally occur if your console and computer are on different bands of a dual-banded router. Put them both on the same band, and if one does not work, try the other band.
- If you see "Forced" version, you should have gotten an error about the game or version not matching. Follow the instructions for the error.

### **I cannot use the automatic installation because it says my files are in OneDrive.**  
You cannot have "OneDrive" in the path where your files exist. The current path will appear at the top of the window when you attempt the automatic installation.  

Move your files somewhere else, or look up how to disable OneDrive. [Here is an example guide.](https://www.thewindowsclub.com/how-to-remove-a-folder-from-onedrive)  
![image](https://user-images.githubusercontent.com/30205550/216226152-bcba90ca-d70b-440c-8605-96c01e672b64.png)  

### **I can't legalize a newly released Pokémon.**  
The Pokémon must first be legal in base PKHeX. Normally, Wonder Cards are bundled into stable releases.
- If it is a new event Pokémon, wait until a Wonder Card is released on Project Pokémon [Event Gallery](https://projectpokemon.org/home/files/category/2-event-gallery/) or the [Github repository](https://github.com/projectpokemon/EventsGallery). A Wonder Card is NOT a `pk8`/`pk9`/etc. file; putting Pokémon files into this directory will not work. The file extension should be something like `wc8`/`wb8`.
- Create an ``mgdb`` folder in the same directory as PKHeX.exe and put new Wonder Cards inside.
- For new Tera Raid Pokémon, you likely need to [update your PKHeX to UNSTABLE development builds](https://projectpokemon.org/home/files/file/2445-pkhex-development-build/). You can also try [Installing Bleeding Edge Releases](https://github.com/santacrab2/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins#installing-bleeding-edge-releases) if you are able to build the programs yourself.
- For new Pokémon GO Pokémon, you can build [PGET](https://github.com/projectpokemon/PoGoEncTool) and extract the pkl files to put in the same folder as PKHeX.exe. Remove these pkl files when a new stable PKHeX is released.
- Restart PKHeX afterwards.

### **When I click "Connect", the program freezes or I get an error about a connection attempt failing.**  
![image](https://github.com/architdate/PKHeX-Plugins/assets/30205550/0c0bd1d0-c21a-4c0d-9a0e-314a7f52c10f)  
Please carefully review the [Troubleshooting Connection Errors for sys-botbase](https://github.com/kwsch/SysBot.NET/wiki/Troubleshooting-Connection-Errors) page or [Troubleshooting Connection Errors for USB-botbase](https://github.com/kwsch/SysBot.NET/wiki/Configuring-a-new-USB-Connection#troubleshooting) depending on what you are using.

### **When I try to Generate Living Dex with LiveHex, changing the box overwrites what I had.**  
You need to disable "Read on Changed Box" so changing the box does not erase the currently loaded mons. Every box must be written individually.

# I have read all of this, but nothing is working.  
- If these still don't resolve your issue, come to the ALM Discord linked on the repository's [main page](https://github.com/santacrab2/PKHeX-Plugins#support-server).
- Ask any PKHeX-Plugins questions in **#alm-livehex-help**.
- Do **not** ask any PKHeX-Plugins (Auto-Legality Mod or LiveHeX) questions in **#general-pkhex** or any other channel in PKHeX Development Projects Server. **Please join the support server The Sea Tavern.**