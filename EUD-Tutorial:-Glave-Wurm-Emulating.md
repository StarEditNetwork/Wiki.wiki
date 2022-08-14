Originally from EUD Documentation thread on staredit.net by Sayoka

Emulating the Mutalisk's Glave Wurm is difficult because of the requirements of the weapon behavior. Normally if you set a weapon's behavior to Bounce it will not actually bounce because the requirements haven't been met.

![tDmAzC2](https://user-images.githubusercontent.com/83734893/184557968-296a0420-22da-4319-936e-63986091b0ff.jpg)

Glave Wurm has SpecialState1 frames which allow it to create an additional bullet. Most images do not have this property and the ones that do are not ideal as bullets. However, Nuke Beam has both the SpecialState1 frames and a very small profile.

Datedit>Image>Nuke Beam>Iscript ID. Change it to Glave Wurm. If you don't want to to be red you can change the draw function to something else.

Because nuke beam isn't a unit or bullet we will have to jump through a lot of hoops to turn it into a bullet.

* Datedit>Sprite>Image>Nuke Beam. Choose a unit you won't use like an unused unit.
* Datedit>Flingy>Unused Unit. Change the speeds to what you want. Change the Move Control to Partially Morbile, Weapon.
* Datedit>Weapon>Graphics>Unused Unit. Change the weapon you want.
* Datedit>Weapon>Behavior>Bounce.

Note that because we used the Glave Wurm iscript it will create both 'Glave Wurm/Seeker Spores Hit' and 'Glave Wurm Trail' images. You can change these sprites to what you want and/or change the draw functions of them. If you do change them then the normal Mutalisk's glave wurm will be affected by these changes.

