Originally from EUD Documentation thread on staredit.net by Sayoka.

http://farty1billion.dyndns.org/EUDDB/?pg=entry&id=531

http://farty1billion.dyndns.org/EUDDB/?pg=entry&id=528

By using these EUDs we can pinpoint the screen location to the pixel. There are, however, limitations to what we can do with this.

* The values are counted in pixels. Each terrain tile has 32 pixels.
* The values start from the top left both for the map (which can be seen at the bottom left in SCMD) and for the screen.
* Because the values start at the top left you will not be able to detect the rightmost and bottommost screen positions.
* The screen resolution of BW is 640x480. You can calculate the center of the screen by offsetting the EUD values by 320x240. I'm not sure how it works in remastered.
* The player ID for screen coordinates is shared for all players locally. This means that if you use a trigger that affects all players (e.g. create unit) it will desync.
* Trigger actions that would be safe to use would be things such as display text, center view, play wav, etc.