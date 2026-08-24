This document details the abbreviations that are made in this patch due to
screen space limitations.  

It contains minor spoilers.



<!--=========================================================================-->
# Characters
<!--=========================================================================-->
Character names are limited to 7 glyphs in the unmodified game due to screen 
real estate on the customization screen and tournament brackets. This patch 
makes the game render smaller glyphs, which increases this limit to 9. However,
Some English character names are too long even with this increased limit.

#### Tsurugi and Yaiba
   Tsurugi and Yaiba (Saber and Blade) are sometimes rendered as one combined
   name in the unmodified game, i.e.:  
   ツルギ／ヤイバ  
   Because "Saber/Blade" is too long, this patch renders their combined name
   as "S/B" instead.

#### Autonomous Robo
   You battle a handful of autonomous robos throughout the game. In the 
   unmodified game, their name is shown as:  
   自律機動型  
   This translates to something like "autonomous mobile type". An ideal 
   translation would be "Autonomous Robo", but that is too long. Even 
   "Autonomous" by itself is too long. This patch renders their name as
   simply "Auto".



<!--=========================================================================-->
# Robos / Parts
<!--=========================================================================-->
Parts names are limited to 11 glyphs in the unmodified game due to screen 
real estate on several different screens. This patch makes the game render
smaller glyphs, and widens various windows, in order to increase this limit to 
16. This adequately covers every robo and part in the game for most screens, 
except for the below cases.

1. The "Details" window for guns (can only fit 14 glyphs)
2. The "Details" window for bombs (can only fit 14 glyphs)
3. The "Details" window for pods (can only fit 14 glyphs)
4. The "Details" window for gunners (can only fit 14 glyphs)

The following abbreviations apply to only the screens listed above.
(In the below names, "[]" is used as a stand-in for the blast type icon)

#### Guns
   There are no guns longer than 14 glyphs, so no abbreviation is needed.

#### Bombs
   - "Submarine Bomb[]" renders as "Submarine[]"
   - "Twin Snake Bomb[]" renders as "Twin Snake[]"

#### Pods
   There are no pods longer than 14 glyphs, so no abbreviation is needed.

#### Gunners
   - "Satellite Gunner" renders as "Satellite Gnr."
   - "Throwing Gunner" renders as "Throwing Gnr."

