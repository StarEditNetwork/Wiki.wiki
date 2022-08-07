DRAWING FUNCTIONS (Originally from EUD Documentation thread on staredit.net by Sayoka)

I changed the drawing functions of archon energy to see what each would do. I have not tested it on other images but it should give you a general idea.

![reqCnRR](https://user-images.githubusercontent.com/83734893/183308221-19aba7db-0972-44f1-88ca-9de0cdbe6fab.jpg)


|id|Ripped Enum Name|DatEdit Description|Farty1billion Description|
|--|---------|-------------------|-------------------------|
|0|RLE_NORMAL|Normal Draw|normal|
|1||Unk 1|doesn't draw hallucination|
|2||Enemy Unit Cloaking (+Spell)|non-vision cloaking|
|3||Own Unit Cloaking (+Spell)|non-vision cloaked|
|4||Ally Cloaking|non-vision uncloaking|
|5||Own Unit Cloaking (+Spell)|vision cloaking|
|6||Own Unit Cloaking (+Drawing)|vision cloaked|
|7||(Crash)|vision uncloaking|
|8||EMP Shockwave|EMP|
|9||Use Remapping|uses remapping|
|10|RLE_SHADOW|Shadow/FoW (dark.pcx)|shadow|
|11|RLE_HPFLOATDRAW|Unk 11|HP bar|
|12|RLE_TEXTURE|Warp Flash (Crash on Staredit)|warp flash|
|13|RLE_SELECTDRAW|Don't Mirror Frames|selection circle remapping|
|14|RLE_PLAYER_SIDE|Unk 14|draw original player color (used for flags -- player color stored in draw data)|
|15||Hide Graphics|draw update rect|
|16||Hallucinated|hallucination|
|17||Warp Flash|warp flash|


* 8: For some reason it will duplicate the archon beings. They do not shoot 2 beams.
* 11: It will crash SC.
* 12: Not visible in remastered. Uses Warp Texture (210 in images) texture when a building warps in.
* 15: Selection box will change size because of the archon animations.
* 17: It will fade from pure white and play a death animation. This is only visual. Most useful for using on things with short visual time like bullets. Normally used at the completion of a Protoss building.