
<!--=========================================================================-->
# CUSTOM ROBO GX Unofficial Localized English Fan Translation Patch
<!--=========================================================================-->
|                |                                                             |
| -------------- | ----------------------------------------------------------- |
| Author         | Ganenis                                                     |
| Version        | 1.0.1                                                       |
| Date           | 2026.08.31                                                  |
| GitHub Project | https://github.com/Ganenis/Custom-Robo-GX-English           |



<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## About
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
This is an unofficial fan patch that can be applied to the Game Boy Advance
game, "Custom Robo GX", to make it playable in English. The game itself is NOT 
included. You must supply your own copy of the game.  

This patch is not affiliated with or endorsed by Nintendo or NOISE.  
Copyrights for the original game belong to Nintendo and NOISE.  

This patch is for personal use only, and is not for sale. This patch may be
freely distributed. Do not distribute the original ROM, and do not distribute
pre-patched ROMs.  

<!----------------------------------------------------------------------------->
### Additional Documentation
<!----------------------------------------------------------------------------->
Included with this patch is a "DOCS" folder. The folder contains documentation
about the game, the localization, and known technical issues. The documents are
.md (Markdown) files, but are formatted to be readable in a regular text editor.



<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Version History
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
See DOCS\VERSION_HISTORY.md.



<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## How to Apply the Patch
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
This patch can only be applied to an unmodified ROM of Custom Robo GX.

In order to apply the patch, use a patching tool designed for .bps patches, such
as "Floating IPS" (FLIPS).

It is always recommended that you make a backup of your unmodified ROM before 
attempting to patch.

Steps using FLIPS:
1. Run FLIPS
2. Click "Apply Patch"
3. Choose the included .bps file
4. Choose your unmodified Custom Robo GX ROM
5. Enter a new name for the patched ROM, then click "Save"

This will create a patched GBA ROM. Simply load it in your emulator, flashcard, 
or FGPA device of choice.

<!----------------------------------------------------------------------------->
### Checksum
<!----------------------------------------------------------------------------->
Use the below checksums to verify that you have the correct files.

  ####     Custom Robo GX (J) Unmodified ROM
|        |                                          |
| ------ | ---------------------------------------- |
| Size   | 8.00 MB                                  |
| CRC32  | f533dc13                                 |
| MD5    | ae35fb67a74c92a3f063408fd0bc4a29         |
| SHA-1  | 0b5ce051aa1fd83ab0ec79122b07b02bb41096a5 |

  ####     English Patched ROM
|        |                                          |
| ------ | ---------------------------------------- |
| Size   | 8.00 MB                                  |
| CRC32  | 8a05689d                                 |
| MD5    | 4dcf36f6a7bb413233c4f7c7e5c50071         |
| SHA-1  | e033251c780dbbd83b15623159b743d2e624d8a0 |



<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Localization and Translation Notes
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
This patch makes the game fully playable in English, including all single player
and multiplayer content. 

The English script is localized, taking its cues from the official English
Custom Robo games. 

Characters, locations, parts names, terminology, etc use their existing English
names, if available. Most characters without official English names are given 
fan-made English names. Some terms unique to this game are given fan-made
English names. 

Japanese specific jokes/cultural references/idioms/etc are localized, while
making an effort to stay as close to the original meaning as possible.

The actual story is unchanged.

A small handful of abbreviations are made due to screen space constraints.
See DOCS\LOCALIZATION\ABBREVIATIONS.md for details.

In-game credits are translated directly. No additions or removals are made.

Additional details regarding localization changes are available in the 
DOCS\LOCALIZATION folder.

The translation workflow and AI tools used are documented in the
DOCS\TRANSLATION.md document.



<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Known Issues
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
Known issues are summarized below, with more details available in 
DOCS\ISSUES.md.  

If you discover a new issue, please check the "Contact" section of this README
and reach out.

#### Known Hardware / Emulator Issues
   Currently, there are no known hardware or emulator issues caused by the patch
   itself. There are a couple known issues playing the unmodified game, which
   this patch does not fix.  

   -  Playing on certain flashcards may require additional patches to change the
      game's EEPROM save type to SRAM.

   -  VS mode does not seem to work on mGBA.

#### Known Bugs
   There are currently no known bugs.

#### Save Files 
   .sav files are often compatible between different patch versions, but
   compatibility is not guaranteed.


<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## In-Game Help
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->

#### Passwords
   The game features a password system to unlock small bonus scenes and
   additional parts. This patch localizes these passwords into English. 

   The new passwords are documented in DOCS\GAME\PASSWORDS.md.

#### Custom Robo Battle Revolution Event
   The game has a bonus event that is unlocked by using a GameCube link cable
   with Custom Robo Battle Revolution. The method to unlock the event is
   cryptic, and I have not seen it concisely documented in English. 

   A guide to trigger the event is provided in DOCS\GAME\LINKEVENT.md.



<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Credits
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
-  Hacking by Ganenis.  
-  Sprite/graphics changes by Ganenis.  
-  English localization by Ganenis with AI translation assistance.  



<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Contact 
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
If you discover an issue, or if you have questions or feedback, please reach 
out. Email is preferred.

| Contributor  | Contact Type | Contact Info                                   |
| ------------ | ------------ | ---------------------------------------------- |
| Ganenis      | Email        | ganenis@protonmail.com                         |
| Ganenis      | GitHub       | https://github.com/Ganenis                     |
