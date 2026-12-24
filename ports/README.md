Put each port in its own folder here, laid out like this:

```
ports/mygame/
  My Game.sh           starts the game
  port.json            what PortMaster shows
  README.md            thanks, and the controls
  gameinfo.xml         the same for the device's own menu
  screenshot.jpg       640x480
  cover.jpg            640x480
  mygame/              the game itself, with its licenses in mygame/licenses/
```

`./port new mygame "My Game"` makes all of that for you, with notes on what to fill in.
