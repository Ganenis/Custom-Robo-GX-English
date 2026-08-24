This document provides steps on how to unlock the optional post-game Custom
Robo Battle Revolution game link event. 



<!--=========================================================================-->
# Custom Robo Battle Revolution Link Cable Event Summary
<!--=========================================================================-->
Custom Robo GX has an unlockable bonus event triggered by using a GameCube link
cable to connect your Game Boy Advance to Custom Robo Battle Revolution (the
Japanese version of "Custom Robo" released in North America).

The event lets you fight the secret boss, Rising Chimera, and gives you a few
other goodies.

This patch is compatible with this link event.


<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Description of the Event
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
When you trigger the event, your save slot will be updated as outlined below,
assuming you have not already triggered the event on that save slot before:

 - The Dark Arena will be accessible in the Fierce Battle Arc (Grand Battle).
   Going there lets you fight Rising Chimera. It can be refought any number of
   times.

 - Dark Star holosseum unlocked

 - Sudden Death holosseum unlocked

 - Plain Stage holosseum unlocked

 - Gigantic Stage (Giant Stage) holosseum unlocked

 - Receive a Dodecan Turbo (Gigantron Turbo)



<!--=========================================================================-->
# High Level Steps
<!--=========================================================================-->
Following these steps updates your save file.

1. Plug your Game Boy Advance with Custom Robo GX into slot 4 of your GameCube
   using a Game Boy Advance to GameCube link cable
2. Turn on the GBA, and hold START+SELECT to stay on the "GAME BOY" screen
3. Boot up Custom Robo Battle Revolution
4. Go to the Options menu
5. In quick succession, press down on the D-pad 3 times, then START
6. Follow the on-screen prompts on the GBA to apply the event to your desired
   in-game save files
7. Once completed, turn off the GBA. 
8. When you turn it back on, your goodies should be unlocked.




<!--=========================================================================-->
# Detailed Steps Using Dolphin
<!--=========================================================================-->
Below are steps to unlock the Rising Chimera secret boss battle using emulators.


<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Prerequisits
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
This tutorial assumes you have some basic familiarity with using emulators and
loading ROMs.

This tutorial assumes you are working with an 8KB .sav file for your patched
Custom Robo GX. Alternative save file methods will not work with these steps.

For this tutorial, you will need:
1. Dolphin emulator (I used version 2603a)
2. Your binary of the Game Boy Advance BIOS
3. Your ISO of Custom Robo Battle Revolution
4. Your patched (or unpatched) ROM of Custom Robo GX
5. Your .sav file for Custom Robo GX

On Custom Robo GX, you will need to have played through the main story and
unlocked the Fierce Battle Arc (Grand Battle). You can perform the link cable
steps before that, but either way, you won't be able to actually fight Rising
Chimera until then.

You should not need to make any progress on Custom Robo Battle Revolution.


<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## Link Cable Steps
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
1.  Open Dolphin, but do not start Custom Robo Battle Revolution yet
2.  Click "Controllers" to open the Settings menu Controllers tab
3.  Change Port 4 to "GBA (Integrated)". You may want to click the "Configure"
    button on Port 4 in order to see/change the buttons for the GBA window.
4.  In the Settings window, change to the GameCube tab
5.  Ensure that "Run GBA Cores in Dedicated Threads" is checked
6.  Under GBA Settings, point the "BIOS:" option to your GBA BIOS file
7.  Under GBA Settings, point the "Port 4 ROM:" option to your Custom
    Robo GX ROM
8.  Ensure that "Save in Same Directory as the ROM" is checked
9.  Create a copy of your Custom Robo GX .sav file
10. Rename your copied .sav file to include "-4" at the end of the file name.
    For example, if your save file is named "Custom Robo GX English.sav", create
    a copy named "Custom Robo GX English-4.sav" (This is the .sav file that
    Dolphin will read/write to)
11. Make sure your "-4.sav" file is in the same directory as your patched
    CRGX ROM
12. Close the Settings menu
13. Start Custom Robo Battle Revolution
14. In the Game Boy Advance window, while on the "GAME BOY" bootup screen,
    before Custom Robo GX actually starts: press and hold the START and SELECT
    buttons together to stay in the BIOS (the rainbow "Nintendo" logo under
    "GAME BOY" should disappear)
15. In the GameCube window, press START to get to the Mode Select menu
    (main menu)
16. Use the control stick to move down to the fourth option (Options) and
    press A
17. On the Options screen, in quick succession, press D-pad down three times
    followed by START. The timing for inputting the button combo is surprisingly
    tight. If you mess up, you can try again without leaving the Options screen.
    Once the code is successfully entered, the Nintendo logo should appear on
    the GBA screen, and you should get taken to a menu where you can choose one
    of your in-game CRGX save slots.
18. On the GBA, choose the file you want to unlock the Rising Chimera fight and
    press A
19. Press A again to confirm
20. If you see a screen with several lines of Japanese text and arrows that say
    "OK!", the process succeeded.
21. Shutdown the emulator.
22. Rename your "-4" .sav file as appropriate for use in your other
    emulator / flashcard.


<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
## In-Game Steps to fight Rising Chimera
<!--=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-->
After performing the above Link Cable steps, simply go to the Dark Arena and 
choose "Enter". It should trigger a dialog scene with the Dark Keeper. Answer
"Yes" to every question to trigger the battle.

Afterward, you can re-enter the Dark Arena to fight Rising Chimera again as many
times as you want.

Defeating Rising Chimera awards you 5000 silver.



<!--=========================================================================-->
# FAQ
<!--=========================================================================-->
#### Does this work with the English Custom Robo (GameCube)?
   No. As far as I know, the code for this link event is only accessible in the
   Japanese version (Custom Robo Battle Revolution).


#### Can you unlock this event on the English patched game on official hardware?
   I am not sure. Theoretically, your flashcard would need to work with a Game
   Boy Advance to GameCube link cable. It would also need to work such that
   Custom Robo Battle Revolution is able to detect the game, as well as read
   from and write to the save data. I am not sure what, if any, flashcards 
   work that way. A reproduction cartridge might work, but I do not know for 
   sure.

   You would also, of course, need a GameCube that can play Japanese games, 
   a copy of Custom Robo Battle Revolution, and a Game Boy Advance to GameCube
   link cable.

   In order to fight Rising Chimera on official hardware, your best bet is 
   likely to dump your 8 KB .sav file from your flashcard onto a PC, use an
   emulator to unlock the event on your .sav file, then transfer it back to
   your card.


#### Can you translate the menus that show on the GBA when unlocking the event?
   No. As far as I understand, the program that shows this menu is not actually
   stored in Custom Robo GX. The program data actually comes from Custom Robo
   Battle Revolution, and is transfered to the GBA. You would need to hack
   Custom Robo Battle Revolution to change this menu, which would likely be very
   difficult and not worth the effort.
