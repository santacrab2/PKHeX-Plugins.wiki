This guide demonstrates the simplest ways to use Auto-Legality Mod (ALM) to generate legal Pokémon using Showdown sets. Showdown sets are used by [Pokémon Showdown](https://pokemonshowdown.com/) to communicate basic competitive information about a Pokémon.

## Creating Showdown Sets
Showdown sets are the easiest method to use ALM. It is highly recommended that you learn to create a Showdown set.

Since Legends: Arceus is not supported on Showdown, you will have to adapt a set from the other formats. You can use `Alpha: Yes` to request that a Pokémon be generated as an alpha.  

1. Navigate to the [Pokémon Showdown Teambuilder page](https://play.pokemonshowdown.com/teambuilder).  

1. Create a "New Team" and set the format to "Ubers" or "Anything Goes".  

1. Click on "Add Pokémon" and start building your sets.  Click on "Validate" afterwards to ensure that your Pokémon are legal.

1. Click on "Import/Export" and copy the sets you want to import into ALM.  

Here is a video of these steps for creating, validating, and exporting a set:  
![showdown](https://user-images.githubusercontent.com/30205550/227680522-60b30888-2d8a-4ef7-8079-46e445542f92.gif)

## Importing Showdown Sets
There are several ways to import a Showdown set into ALM. If you are importing only one Pokémon, it will be added to the active Pokémon panel on the left. If you are importing multiple sets at once, they will be added to the active box.
1. **Import with Auto-Legality Mod**: Click on `Tools > Auto-Legality Mod > Import with Auto-Legality Mod`. You can import multiple sets at once if they are all copied to clipboard. As you can see in the image below, `Ctrl + I` is a shortcut.

    ![import](https://user-images.githubusercontent.com/30205550/227681728-a09a8a11-6a12-42d9-8e19-1e52e888889b.gif)  

1. **Import from File**: If you do not have anything copied to clipboard, trying to import with Auto-Legality Mod will ask you to select a file from your computer. This file should be a text file listing multiple consecutive sets. You can also trigger this by holding `Shift` while clicking `Import with Auto-Legality Mod`.
1. **Import from URL**: To generate Pokémon from a PokePaste or Pastebin URL, copy the URL to clipboard and use `Tools > Auto-Legality Mod > Generate from URL` instead.

## Legalize Active Pokémon / Legalize Active Box / Legalize All Boxes
`Legalize Active Pokémon` is more difficult to use than Importing Showdown Sets. It looks at the basic information entered for the active Pokémon in the left sidebar and then fills in extra information to make it legal.  This option can be found via `Tools > Auto-Legality Mod > Legalize Active Pokémon`. The characteristics that must be legal before you start are the same as those for Importing Showdown Sets.  
- Holding `Ctrl` while clicking `Legalize Active Pokémon` will try to legalize everything in the active box.
- Holding `Ctrl + Shift` while clicking `Legalize Active Pokémon` will try to legalize all boxes.

## My set is still not working!    
If your set is legal on Pokémon Showdown and does not import, visit the [Troubleshooting](https://github.com/santacrab2/PKHeX-Plugins/wiki/FAQ-and-Troubleshooting#troubleshooting) section to learn how to get more help.