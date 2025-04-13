## Generate Living Dex  
* This feature is available under `Tools > Auto-Legality Mod > Generate Living Dex`.
* The Generate Living Dex tool fills your boxes with a living Pokédex including all species available in the loaded save file. If NativeOnly is set, it will generate the regional form for the save.
* This will overwrite any existing Pokémon in your boxes, so it is best to try this with an empty save file.
### Living Dex Settings
* **Include Forms**: Generates all alternate forms for available species. Some games/generations may not have enough box space for all of them. <br>
*if this is the case, ALM will offer to save the overflow into a folder of your choice*
* **SetShiny**: Try to generate Living Dex Pokémon as shiny if possible.
* **NativeOnly**: Only generates Pokemon available in the game version pair. Will also Prefer the Regional Form for species with it for the current game version pair.
* **SetAlpha**: Generates Alpha encounters from LA if possible.

## Generate Transfer Dex
* This feature is available under `Tools > Auto-Legality Mod > Generate Transfer Dex`.
* The Generate Transfer Dex tool fills your boxes with a living Pokédex including all species available in the transfer destination save file.
    * e.g. All the pokemon species in BDSP that can transfer into SV.
* TransferVersion is set in the Plugin Settings.
## Generate Smogon Sets  
* This feature pulls all the sets from the Smogon StrategyDex for a specific Pokémon and generation and converts them into legal Pokémon in your save file.
* To use this, first go to `Options > Settings > Blank Save Version` and pick a game for the appropriate generation and Pokémon.
    * For example, if you want to pull all Tyranitar sets from Gen 7, you can pick any of Sun, Moon, Ultra Sun, or Ultra Moon.
* Set the active Pokémon species in the left panel to the Pokémon of interest. You can leave the rest of the fields as is -- the active Pokémon does not need to be legal.
* Go to `Tools > Auto-Legality Mod > Gen Smogon Sets` to pull the sets.
* If you have **PromptForSmogonImport** on under `Plugin Settings`, you will be asked if you want to import each set. Otherwise, ALM will pull every set that is available automatically.