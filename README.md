# GAME-SDL-PUZZLE-Alizarin_Tetris

## 1.0.7r5 (SDL3)

* **Ctrl+X** quits the game.
* **Alt+Enter** switches between full screen and window.

## 1.0.7r4 (SDL3)

* **Alt+Enter** switches between full screen and window.

## 1.0.7r3 (SDL3)

* This version uses SDL 3 instead of SDL 2. The DLLs it needs are in the release zip; the
  kLIBC runtime (`libcn0`, `libgcc1`) must be installed. Where this file still says SDL2
  below, it describes the earlier release.
* SDL3 for OS/2 is still an alpha port. Building needs the SDL3 tree in `LIBs/LIB-SDL3`
  next to this repository (see the makefile, `SDL3DIR`).
* Tried only in an ArcaOS virtual machine.

Alizarin Tetris is a Tetris-like game with a twist for Unix, Win32 and BeOS systems. It includes multi-player support, user-extensible color, shape and sound styles, can use TCP/IP networking and features a few different AI opponents. It was written using the SDL Library. 
## Authors
* Kiri Wagstaff
* Westley Weimer
* ArcaOS Port: Dave Yeo
## Links
* https://www.wkiri.com/projects/atris/
