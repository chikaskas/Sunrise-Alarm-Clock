ESP32-C3 SuperMini two-socket footprint for KiCad
=================================================

Footprint:
  ESP32C3_SuperMini_Socket_2x08.pretty/
  ESP32-C3_SuperMini_Socket_2x08_P2.54mm_W15.24mm.kicad_mod

Intended use
------------
This is one combined 2x8 through-hole footprint representing TWO physically
separate 1x8 female socket strips. The SuperMini module, with its soldered
male headers, plugs into those sockets.

Assumed common generic SuperMini geometry
-----------------------------------------
- 2 rows x 8 pins
- 2.54 mm pitch along each row
- 15.24 mm centre-to-centre spacing between rows
- Pad drill: 1.0 mm
- Copper pad diameter: 1.8 mm
- Approximate module outline: 18.00 x 22.52 mm
- USB-C end at the top of the footprint

Pad numbering (component side, USB-C at top, viewed from above)
----------------------------------------------------------------
Left row, top to bottom:
  1 = 5V
  2 = GND
  3 = 3V3
  4 = GPIO4
  5 = GPIO3
  6 = GPIO2
  7 = GPIO1
  8 = GPIO0

Right row, top to bottom:
  9  = GPIO5
  10 = GPIO6
  11 = GPIO7
  12 = GPIO8
  13 = GPIO9
  14 = GPIO10
  15 = GPIO20 / RX
  16 = GPIO21 / TX

IMPORTANT LIMITATIONS
---------------------
This is a provisional footprint for the common 2.54 mm-pitch SuperMini layout.
It is NOT guaranteed to fit every board sold as "ESP32-C3 SuperMini". Some
variants use 2.00 mm pin pitch and different row spacing; a community
Elecrow-specific KiCad library documents a physically validated 2.00 mm-pitch,
18.00 mm-row-spacing version. Check the exact board before PCB fabrication.

The 1.0 mm drill is a practical starting value for common 0.64 mm header/socket
pins, but the actual female socket's solder-tail pin diameter should be checked
against its datasheet or with calipers. If the socket pins are thicker, enlarge
the drill accordingly while retaining adequate annular ring.

Keep copper away from the module's antenna end/area. Check socket body height,
module underside clearance, USB connector access, and board-edge clearance in
your mechanical layout. The fab outline is only an approximate module outline.

Installation
------------
In KiCad: Preferences > Manage Footprint Libraries > Project Specific Libraries
> Add existing library, then select this .pretty folder.

This footprint uses pad numbers 1-16 as documented above. Your schematic symbol
must use the same numbering. If your symbol uses another numbering convention,
remap the pad numbers in the footprint or create a matching symbol.
