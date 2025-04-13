## Export Box to ALM Showdown Template  
Exports all Pokémon from the current box using ALM's Showdown template. This includes the standard Showdown set data as well as extra information for `Ball:`, `Language:`, `OT:`, `TID:`, `SID:`, and `OTGender:`.  These templates can then be shared with other users and others applications. They can also be used on Pokémon Showdown, which ignores the extra fields.

## Import PGL Rental Teams
Parses QR code obtained through the Global Link website and generates a team using it. The PGL website has shut down, but teams can still be generated with old QR codes. Have the QR code copied to your clipboard when using this functionality.

## MGDB Downloader  
Downloads the Mystery Gift Database (MGDB) into the `mgdb` folder in the same directory as `PKHeX.exe`. The MGDB is maintained by Project Pokemon Project to document all known Event Pokémon files and Wonder Cards.

The main reason to do this is to update PKHeX to include new Wonder Cards that are not yet packaged in the stable release. However, you can simply download the missing Wonder Cards from [Project Pokémon Event Gallery](https://projectpokemon.org/home/files/category/2-event-gallery/) and only add those specific files. If you still want to download the entire MGDB, this tool allows you to choose whether you want to download the latest stable release or the latest bleeding edge commit. The latest commit will contain everything up to the latest Wonder Cards and files added.

## PKSM Bank Tools
Breaks down a PKSM Bank into the composite Pokémon, or restores them into PKSM Bank format.