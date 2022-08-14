# Part 1:

Originally from EUD Documentation thread on staredit.net by Sayoka

https://user-images.githubusercontent.com/83734893/183540447-2433b59f-9364-4e17-a91f-decf7df589c4.mp4

Turrets are a complicated mess and I haven't fully tested what can be done with them yet. However there are a few factors that determine if a unit can use a subunit.

![wdFxyk0](https://user-images.githubusercontent.com/83734893/183540481-aa7c33ef-1736-465d-8eea-7374e608604c.jpg)

The image must have a .lo* file, normally it's an .lol file but any other file will work as long as it's in the special section of the overlays. The .lo* file's purpose is to create an overlay of an image or unit on top of the base unit. Refinery buildings use them for the gas overlays and workers use it for what they're holding.

* Worker Units
* Refinery Buildings
* Vespene Geyser
* Unknown547
* Battlecruiser
* Goliath Base
* Tank Base
* Vessel Base
* Wraith

1. Datedit>Sprite. Change a turret to the image you want the new turret to be.

And that's it. Normal units work as well and even doodads!

If adding a turret onto a BC/Vessel:

1. Datedit>Unit>Advanced>Subunit1. Change it to tank turret (6).

The Vessel turret is tied to the iscript and can not be changed into a different sprite.

There's a lot of tweaking that can be done to achieve desired effects. You can copy the settings of a tank turret onto another unit to use that as a subunit. Then you can different types of tanks.

Because the walk animations of Goliath turrets are weird, Siege turrets lack movement frames, and the muzzle flash of Tank Turrets may not be desirable you can change the iscript of them into a Vulture's. Vulture iscript only has directional frames, lacks sound, and has no muzzle flash.

1. Datedit>Image>Image of subunit you want to change. Change it into vulture.
2. Datedit>Image>Vulture Shadow. Change the draw function to 17. This hides the shadow after a brief period.

Normally a unit has to stop to attack however we can bypass this by changing the unit AI. Note that the Goliath turret can't turn 360 degrees like the tank.

1. Datedit>Unit>AI Actions>Attack Unit. Change 'Attack (Subunit)' to 'Attack (Building)'.

# Part 2:

https://user-images.githubusercontent.com/83734893/184557826-49a61cd2-2a3f-4a25-87bd-1498ba423f45.mp4

You can make any unit into a subunit by changing its flags.

Datedit>Unit>Advanced. Check Subunit, remove Full-Auto Attack for the unit you want to be a subunit.
Datedit>Unit>AI Actions. You may want to change the behavior of the subunit as they will attack while the base unit is moving.
Datedit>Unit>Advanced. Select the unit you want to hold the subunit (e.g. Goliath) and choose the subunit through the Subunit1 field. Subunit2 doesn't do anything.