Originally from EUD Documentation thread on staredit.net by Sayoka

https://user-images.githubusercontent.com/83734893/183314287-674e5be2-f753-49ab-9401-08683932d423.mp4

This method will let us create medics that can attack, heal, and cast spells. Unfortunately the animations and sound effects do have some issues for all units using medic sprites.

* 1. Datedit>Unit>AI Actions. Set all of the idle actions to 'Idle (Medic)'. This will allow the unit to heal.
* 2. Datedit>Sprite. Change the unit that you want to be a combat medic's sprite to that of a Medic.
* 3. Datedit>Image. Change the Medic's Iscript to a Ghost's. This will prevent rock sprites from creating by adding in casting animations. This is the only iscript that I've found to be compatible.
* 4. Firegraft>Button Set. Add in medic spells.
* 5. Firegraft>Requirements>Technology Using. Set the medic spells to always or if you'd like to gate them behind research remove the current unit is tag.
* 6. Firegraft>Requirements>Order. Set 'Cast Spell (Heal)' to always. The other spells do not have requirements.
* 7. Because we are doing visual changes the unit can't be pre-placed. Create it via triggers or training.

[Attached](http://www.staredit.net/?downloadAttachment=10568&key=1680270) is both the map and eud editor files.