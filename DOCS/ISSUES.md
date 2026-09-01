
This document outlines all known issues at the time of the patch version
release. There may be additional issues discovered in between patched versions
documented on the GitHub page:
https://github.com/Ganenis/Custom-Robo-GX-English/issues



<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Compatibility
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->

<!----------------------------------------------------------------------------->
### Known Hardware and Emulator Issues
<!----------------------------------------------------------------------------->
All currently known hardware and emulator issues are also present in the
unmodified game.

#### Playing on Flashcard
 - Custom Robo GX uses a save type called EEPROM. Some flashcards do not
   support games that read/write save files this way. 

   For example, when attempting to play on an EZ-FLASH IV card, the game
   crashes with an EEPROM exception upon trying to read or write save data 
   (this is true for both the patched game and the unmodified game). 

   If you are playing on a flashcard, and you get a black screen and a white 
   message that has "EEPROM" in the text, you may need to apply an additional 
   patch to your patched ROM. For example, in order to play on the EZ-FLASH IV 
   card, I used a tool called "ezgba" to patch the save type to SRAM. 
   In addition to requiring an extra patch, the EZ-FLASH IV comes with extra 
   quirks, such as needing to wait a few seconds after saving before shutting 
   down in order to ensure the save file actually gets written.

   You will need to apply any additional patches needed to fix EEPROM saving 
   issues AFTER applying this patch. 

#### mGBA
 - VS Mode does not seem to work on mGBA 0.10.5. You are able to establish a 
   connection, select a stage, and customize your robo. But as soon as the 
   actual match begins, a connection error occurs.  
   This issue occurs with the unmodified game as well.

<!----------------------------------------------------------------------------->
### Known Bugs
<!----------------------------------------------------------------------------->
There are currently no known bugs. If you find one, please report it.

<!----------------------------------------------------------------------------->
### Save Files
<!----------------------------------------------------------------------------->
8.00 KB .sav files are often compatible between the patched version and the 
unmodified version of the game, and between different patch versions, as long
as the player's name only uses English glyphs. However, compatibility is not
guaranteed. It is strongly recommended that you back up your .sav file before
attempting to load the .sav file across different game/patch versions. 

Attempting to load a .sav file in a different version of the game may result in
a "file corrupted" message. If you shut down your emulator or turn off your
hardware before pressing "A" on this message, the .sav file should remain in
tact. However, if you press "A" on this message, your in-game save will be
erased.

There are no known issues caused by cross version save files beyond the
initial file corruption check on game start. If you load a .sav file across
versions, as long as you are able to get to the main menu, your save file
should work. Please report any discoveries to the contrary.

Cross version compatibility has not been tested whatsover for emulators or
hardware that use save file formats other than the standard 8.00 KB .sav format.


<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Finding and Reporting Issues
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
This patch modifies the game's text encoding, and also overwrites the graphics 
data for many of the Japanese glyphs. If you run into text that looks like a 
very long string of gibberish, and/or contains "MissingNo" (garbage) glyphs, 
that most likely means you have found text that was missed during translation
that is rendering in a funky way due to these changes.

If you believe you have found a bug, a major mistranslation, a typo, an 
inconsistent localization (either internally or with officially localized 
Custom Robo games), inconsistent lore, unnatural or awkward English, or
untranslated text, please reach out. 

Please check the "Contact" section of the README for contact info.

When reporting an issue, please provide as much detail as possible.
Include what actions you took in-game to encounter the issue, as well as what
emulator or hardware you were using, the version number of this patch, and if
you applied any other patches or made any other modifications to the ROM.
Screenshots, videos, savestate files, or .sav files are also helpful.
