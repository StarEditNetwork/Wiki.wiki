![deaa534](https://user-images.githubusercontent.com/83734893/183309007-156937b7-08d9-4609-8029-2c18450aefaf.jpg)

The psi field sprite is split into 4 different images (584-587). Replacing another units' sprite with psi field will result in the full circle.

* 584 Top Right
* 585 Bottom Right
* 586 Top Left
* 587 Bottom Left

There are only 3 draw functions that work on Psi Fields that persist. It seems like the remapping is hardcoded? so you can only get blue, however, for some reason the shadow draw function will overlap it. You can see the results in the image posted.

* 6: Own Unit Cloaking (+Drawing)
* 10: Shadow/FoW (dark.pcx)
* 17: Warp Flash

Warp Flash will fade and turn invisible. It does not start out white. The various other cloaking draw functions do work but only for the duration of the cloaking animation.