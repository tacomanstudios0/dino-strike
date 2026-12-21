DINO STRIKE - itch.io upload

1. On itch.io, create a new project and set "Kind of project" to HTML.
2. Upload dino-strike-itch.zip and tick "This file will be played in the browser".
3. Embed options: set the viewport to 480 x 800 and tick "Fullscreen button".
   Tick "Mobile friendly" and set its Orientation to PORTRAIT. If it's left
   on Default or Landscape, Android phones open the game sideways.
4. Save, then open the page on 2-4 devices: one taps HOST, the others tap JOIN
   and type the code (up to 4 players).

Multiplayer uses PeerJS (MIT license, see PEERJS-LICENSE.txt) and its free
public matchmaking and relay servers. They're fine for playing with friends,
but nobody guarantees they stay up. For a big public release, host your own
PeerServer and change the Peer() calls in index.html to point at it.

GRAPHICS: tap 'GRAPHICS: HIGH/LOW' on the title screen or in the pause menu.
LOW = classic 2D (the default). HIGH = 2.5D with depth, shadows and glow.

MODES: ARCADE = endless stages (solo or multiplayer). ADVENTURE = 15 solo missions on a map
(3 worlds, 5 levels each, boss at the end of each world). Earn up to 3 stars per level.
