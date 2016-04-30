### boxes in general
* Some boxes have wholes at the bottom to make sure that water can leave if it comes inside (e.g. via crack). This is no option since little animals can go inside when you use it outside. So when boxes are used all boxes need to be sealed in a dry area. Additionally all elements inside the box (e.g. PCBs) should be coated with polyurethane for example.

### LED strips
* For cost reasons there's no big water tight and impact resistant glass cover all over the scoreboard. Instead of this epoxy-coated strips were chosen. This also avoids the possibility of a fogged glass when the glass cracks since there is no big space under a cover.
* Addressable LED-strips are too expensive but RGB-LEDs are really common. So we choose standard RGB-strips.
* For a better contrast (readableness) the black-PCB-ones were chosen.

### LED-strip-connections
* At least there are three ways to connect: waterproof connectors, waterproof boxes around a connection and self-sealing tape. 
  * Waterproof connectors are to expensive (5€*2/connection)
  * Waterproof boxes aren't cheap, too. In addition there might be the problem of water standing inside the housing if there's a crack.
  * So self-sealing tape was chosen as a simple, UV-resistant and hopefully watertight cover with no big space inside. Underneath solder joints are covered with hot glue to protect it mechanically since solder can creep into the wire, covering single wires and encourage cable break this way. 

### PCB-housing
* Waterproof boxes are to expensive (10€)
* So 3D-printed boxes made of ABS were chosen with elring "Dirko sealing compound" since big sealing rings are expensive and we have a little bit of that stuff here. Later we can try silicone sealing. Maybe that's possible since the silicone is surrounded by ABS (no direct UV-light).
* For cost reasons all cables are connected via cable glands.

### Wiring
* For the connection between the LED-strips and the controller boxes we chose a PU-cable with 4x0.5mm².
* The wire will be fixed by cable clamps.

### PCB
* The bus between the main controller and the uCs I2C will be used since the multi processor communication UART-mode needs 9-bit-frames and for example a Raspberry Pi doesn't support this by default. Additionally with I2C clients have the chance to signalize when they're busy.
* Since the Raspberry Pi I2C runs at 3.3V, the uC should run at 3.3V.
* The PCB needs 12V to power the LEDs.

