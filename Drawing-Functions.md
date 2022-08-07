DRAWING FUNCTIONS (Originally from EUD Documentation thread on staredit.net by Sayoka)

I changed the drawing functions of archon energy to see what each would do. I have not tested it on other images but it should give you a general idea.

![reqCnRR](https://user-images.githubusercontent.com/83734893/183308221-19aba7db-0972-44f1-88ca-9de0cdbe6fab.jpg)

DatEdit Descriptions:

> 0: Normal Draw
> 1: Unk 1
> 2: Enemy Unit Cloaking (+Spell)
> 3: Own Unit Cloaking (+Spell)
> 4: Ally Cloaking
> 5: Own Unit Cloaking (+Spell)
> 6: Own Unit Cloaking (+Drawing)
> 7: (Crash)
> 8: EMP Shockwave
> 9: Use Remapping
> 10: Shadow/FoW (dark.pcx)
> 11: Unk 11
> 12: Warp Flash (Crash on Staredit)
> 13: Don't Mirror Frames
> 14: Unk 14
> 15: Hide Graphics
> 16: Hallucinated
> 17: Warp Flash

Farty1billion Descriptions:
> 0 - normal
> 1 - doesn't draw hallucination
> 2 - non-vision cloaking
> 3 - non-vision cloaked
> 4 - non-vision uncloaking
> 5 - vision cloaking
> 6 - vision cloaked
> 7 - vision uncloaking
> 8 - EMP
> 9 - uses remapping
> 10 - shadow
> 11 - HP bar
> 12 - warp flash
> 13 - selection circle remapping
> 14 - draw original player color (used for flags -- player color stored in draw data)
> 15 - draw update rect
> 16 - hallucination
> 17 - warp flash


> 8: For some reason it will duplicate the archon beings. They do not shoot 2 beams.
> 11: It will crash SC.
> 12: Not visible in remastered. Uses Warp Texture (210 in images) texture when a building warps in.
> 15: Selection box will change size because of the archon animations.
> 17: It will fade from pure white and play a death animation. This is only visual. Most useful for using on things with short visual time like bullets. Normally used at the completion of a Protoss building.