Originally from EUD Documentation thread on staredit.net by Sayoka

![VwnOyxO](https://user-images.githubusercontent.com/83734893/184557884-07b203c4-f515-439d-91e2-9ffcef609b49.jpg)

https://user-images.githubusercontent.com/83734893/184557903-9ab451a8-ff5a-412c-b99f-ae28bd6e96c8.mp4

https://user-images.githubusercontent.com/83734893/184557904-82b3297a-65e4-4932-89fb-975ff7cd470d.mp4

You can add additional images to units by changing the iscripts of their shadows. This will only work if the iscript you use creates an image. Iscripts will point directly to the GRP file which we can not edit.

Datedit>Image>Unit Shadow. Change the shadow iscript.

Some interesting, yet flawed, iscripts to use would be Psi Field Type1 and Science Vessel(Base). The psi field iscript generates 3 quarters of the pylon aura with the first quarter seen at the top right. Since we can't edit the GRP files there is no way to fill in that quarter. The vessel iscript creates a turret. In order for the base unit to attack you will need to disable the attack frame calls.

Datedit>Image>Science Vessel (Turret)>General Properties. Uncheck Use Full Iscript.