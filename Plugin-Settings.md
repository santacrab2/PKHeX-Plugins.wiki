## Plugin Settings  
This page describes further settings that you can change to customize PKHeX-Plugins for your own use.

These can be accessed under `Tools > Auto-Legality Mod > Plugin Settings`.  

### Connection  
- **LatestIP**: Stores the last IP used by LiveHeX.
- **USBBotBasePreferred**: Allows LiveHeX to use USB-Botbase instead of sys-botbase.
- **UseCachedPointers**: If set to "true", Pointer Lookup (pointer reads and block key reads) will cache resolved pointer offsets, which makes them faster to access for later reads. Do not enable this unless you are certain that your pointer reads do not change during game operation, or else you may be reading/writing data at incorrect locations.

### Development  
- **EnableDevMode**: DEVELOPERS ONLY. This setting ignores version mismatch errors between PKHeX.Core and Auto-Legality Mod, and skips Switch connection checks for correct game, correct versions, and correct sys-botbase. This should only be used if you understand what you have chosen to ignore; you may cause bad behavior in-game by writing into unknown RAM if you continue using this normally without understanding what you have done.

### Customization
- **ForceLevel100for50**: Up levels requests set to level 50 to level 100.  
- **ForceSpecifiedBall**: Attempts to use `Ball:` to specify the Poké Ball if legal.
- **PrioritizeGame** / **PrioritizeGameVersion**:
    - If **PrioritizeGame** is set to `False`, ALM will ignore **PrioritizeGameVersion** and look for Pokémon encounters starting from the most recent game to the oldest game.
    - If **PrioritizeGame** is set to `True` and **PrioritizeGameVersion** is set to `Any`, ALM will try to generate a Pokémon from the current loaded save game version first before checking other games.
    - If **PrioritizeGame** is set to `True` and **PrioritizeGameVersion** is set to a specific game, ALM will try to generate a Pokémon from that game first.
- **SetAllLegalRibbons**: Adds all ribbons that are legal according to PKHeX legality. In Generation 8 games, a random Mark will be added if it is legal. If you are setting ribbons with batch commands, disable this setting.
- **SetBattleVersion**: If enabled, ALM will set all past-generation Pokémon as Battle Ready for games that support it.
- **SetMatchingBalls**: Attempts to match a Poké Ball to the color of the Pokémon when legalizing. Nonshiny Pokémon colors are based on the Pokédex color, while shiny Pokémon colors are implemented specially for ALM.

### Legality  
- **PrioritizeEncounter**: Allows the user to set a custom priority order of encounters that will be used to generate Pokémon.
- **EnableEasterEggs**: Produces an Easter Egg Pokémon if the provided set is illegal.
- ** Timeout**: Maximum time in seconds to try a Pokémon set. This prevents the plugin from hanging on bad sets, but can fail to generate extremely niche sets if set to low.

### Living Dex  
- **Include Forms**: Generates all alternate forms for available species. Some games/generations may not have enough box space for all of them.
- **SetShiny**: Try to generate Living Dex Pokémon as shiny if possible.
- **NativeOnly**: Only generates Pokemon available in the game version pair.
- **SetAlpha**: Generates Alpha encounters from LA if possible.

### Miscellaneous  
- **GPSSBaseURL**: Base URL for GPSS features.
- **PromptForSmogonImport**: Used for `Generate Smogon Sets`. If set to true, ALM will ask for approval for each set before attempting to generate it.
- **UseCompetitiveMarkings** / **UseMarkings**: If **UseMarkings** is enabled, markings will be applied when applicable for the Pokémon's IVs. These do not take Hyper Training into account and should not be confused with [Marks](https://bulbapedia.bulbagarden.net/wiki/Mark). 
    - If **UseMarkings** is enabled and **UseCompetitiveMarkings** is disabled, ALM uses PKHeX's default behavior.  An IV of 31 will be set to blue, and an IV of 0 will be set to red.
    - If **UseMarkings** and **UseCompetitiveMarkings** are both enabled, ALM sets IVs of 31 blue and IVs of 30 to red.
- **RandomTypes**: Set what type of pokemon to create when creating a random team.

### Trainer Data  
- **AllowTrainerOverride**: Accepts `OT:`, `TID:`, `SID:`, and `OTGender:` as additional elements of a Showdown set. These may not be preserved if it is not possible for legality.
- **DefaultOT**: Default OT name to use while generating Pokémon if no trainer data is found.
- **DefaultTID16**/**DefaultSID16**: Default 5 digit TID and SID to use while generating Pokémon if no trainer data is found.
    - Refer to [this image](https://github.com/kwsch/SysBot.NET/wiki/Legality#custom-trainer-data) to learn how to find these values; you should not be entering a 6 digit TID if you did this correctly.
- **UseTrainerData**: Enables use of custom trainer data. See the [Using Custom Trainer Data](https://github.com/santacrab2/PKHeX-Plugins/wiki/Trainer-Data) page for how to set this up.