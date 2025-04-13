# Installing Stable Releases
Stable builds are recommended for the vast majority of users. They are are posted on GitHub. Please note that you must install the correct stable release of PKHeX-Plugins for each stable version of PKHeX. Mismatched plugins will not work.

To update, simply redo the installation in a new, empty folder. Move the ``trainers`` folder along with any other folders from your PKHeX installation from your old PKHeX directory and discard the rest.

## Automatic Installation (only if latest release matches latest PKHeX)  
This installation method simply requires you to download an exe and run it. If you still cannot get this to work or if both latest versions are not the same, follow the [Manual Installation](https://github.com/santacrab2/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins#manual-installation-or-installing-older-releases).  

1. Download the `almsetup_stable.exe` executable from the [Releases page](https://github.com/architdate/PKHeX-Plugins/releases). Do not download the source code.  
   ![](https://user-images.githubusercontent.com/30205550/95658946-a3fc3180-0ae3-11eb-9d92-194effaf8712.png)  

1. Put `almsetup_stable.exe` in a clean, empty folder. Be sure that you are in a location where you have permissions. Good locations are within your Documents folder or on your Desktop. Do not place this folder in OneDrive or in any system location such as System32.
1. **Warning**: The next step will close all open PKHeX windows. Save your progress before continuing.
1. Double-click `almsetup_stable.exe`. Allow the program to run. This should install stable PKHeX-Plugins properly and complete all other tasks required.
    - If this fails, then the latest version of PKHeX does not match the latest version of Auto-Legality Mod. Read the section below for manual installation.

[Here is a video of the above 4 steps if it is still confusing.](https://user-images.githubusercontent.com/30205550/227678351-78c8f80b-9233-4942-8a95-0bf849322458.gif) **Essentially, you are downloading a file and double-clicking it.**  


## Manual Installation or Installing Older Releases  
These are the installation instructions for manually installing the plugins.  
PKHeX-Plugins only works with the matching version of PKHeX. This is how you can check that the versions are the same.
1. Go to the PKHeX-Plugins [Releases](https://github.com/santacrab2/PKHeX-Plugins/releases) page and find the release you want to install. The red box highlights the version. Download the `PKHeX-Plugins.zip` file. Do not download the source code.  
    ![image](https://user-images.githubusercontent.com/30205550/216202504-930626f0-7572-4ea3-8b38-ad065d383c60.png)  
1. Go to the PKHeX [Download](https://projectpokemon.org/home/files/file/1-pkhex/) page and find the matching version.
    - The regular Download button on the top right will give you the latest version.
    - Older versions are available from the drop-down. Click to change to the correct version and then download it.  
    ![image](https://user-images.githubusercontent.com/30205550/216234352-20d1b092-a52f-4d70-aef1-a8bd3b44db77.png)  

1. Right-click and extract the PKHeX archive to a location where you have permissions. Good locations are within your Documents folder or on your Desktop. Do not place this folder in any folder named "OneDrive" or in any system location such as System32.
1. Create a new folder named `plugins` in the same directory as `PKHeX.exe`.  
![](https://user-images.githubusercontent.com/30205550/94995896-e57e6100-0566-11eb-9d99-04ead93a0aa6.gif)

1. Extract the `dll` files from the PKHeX-Plugins zip file and put them in the `plugins` folder. The `pdb` files can be safely ignored. You can delete the PKHeX-Plugins zip and extracted folder afterwards.  
![](https://user-images.githubusercontent.com/30205550/94996385-098f7180-056a-11eb-94fc-c06d6695bd41.gif)

1. Open PKHeX.exe. The program icon should be blue if you did this correctly. All mod functions and settings should be located in the `Tools > Auto-Legality Mod` menu.  
![](https://user-images.githubusercontent.com/30205550/94996441-64c16400-056a-11eb-9c8b-8c4b99808821.gif)

1. You may optionally choose to set up custom [Trainer Data](https://github.com/santacrab2/PKHeX-Plugins/wiki/Trainer-Data).


# Installing Bleeding Edge Releases
**This is for testing new features only. NOT RECOMMENDED FOR GENERAL USE. DO NOT PROCEED UNLESS YOU ARE WILLING TO ACCEPT ERRORS.** Revert to stable builds if problems arise.
1. To test PKHeX-Plugins on the latest commit, you can [build the plugins yourself](https://github.com/santacrab2/PKHeX-Plugins#building). If you do not know how to do this, this is likely not the version for you.
1. Bleeding Edge PKHeX-Plugins should be paired with the [Development Build](https://projectpokemon.org/home/files/file/2445-pkhex-development-build/) of PKHeX.

*You can also simply run setup_stable.exe and type 'dev' when prompted. The exe will download the latest commit development builds for both ALM and PKHeX.*

# More Help  
If you have followed everything on this page and still cannot get your installation to work, visit [Troubleshooting](https://github.com/santacrab2/PKHeX-Plugins/wiki/FAQ-and-Troubleshooting#troubleshooting) for more help.