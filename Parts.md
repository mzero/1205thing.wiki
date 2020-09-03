## Microcontroller

| Qty | Device | Model | Notes |
| :--: | :--: | :-- | :-- |
| 1 | microcontroller | [Feather M4 Express](https://www.adafruit.com/product/3857) | |
| -or- | microcontroller | [Feather M0 Express](https://www.adafruit.com/product/3403) | cheaper board with fewer resources, but plenty for this job |
| 1 | display | [FeatherWing OLED Display - 128 x 64](https://www.adafruit.com/product/4650) | the new hotness |
| -or- | display | [FeatherWing OLED Display - 128 x 32](https://www.adafruit.com/product/2900) | smaller display, but costs a little more, and might be more in stock! |

In theory you can make adapt this build for any Feather sized microcontroller board, or really any other size board like an Arduino or Teensy. You need to make sure that the board and output for PWM signals, and that they can be run at a moderate fast (~100kHz) carrier frequency. I know the above two work, they are cheap, flexible, and can run CircuitPython.  If you use something else, you may need to adjust the code, and check with GPIO pins are going to work for this.

The display is not strictly required - but having a small display can be very handy, and these two units also have three small buttons so you can interact with your code directly on your unit. Worth every penny if you ask me!


## Electronics

| Qty  | Device | Value | Part | Notes |
| :--: | :--: | :--: | :--: | :-- |
| 1 | capacitor | 10µF electrolytic | C1 | for power conditioning |
| 4 | capacitor | 100nF ceramic | C2 ~ C5 | for the PWM filter |
| 1 | diode | 1N4001 | D1 | for power polarity protection, any 400x should do |
| 8 | resistor | 33kΩ | R1 ~ R8 | 1% would be nice |
| 8 | resistor | 56kΩ | R9 ~ R16 | 1% would be nice |
| 4 | resistor | 560Ω | R17 ~ R20 | for the PWM filter |
| 2 | op amp | LM324 | U1, U2 | quad opamps, single supply |

You have some leeway on the component for the PWM filter - see the [[Design]] page.

You may want 1kΩ resistors to put on the outputs, and/or 100pF caps for the op amp feedback. I didn't use them, and there's barely room for them on the board, but you might eventually want them.

## Other parts

| Qty | Device | Notes |
| :--: | :--: | :-- |
| 1 | [FeatherWing Doubler](https://www.adafruit.com/product/2890) | tiny proto boards with sockets for the microcontroller and display. |
| 1 | [Perma-Proto baord](https://www.adafruit.com/product/1609) | so you can solder up your build after you breadboard it. |
| 4 | 5-pin connectors | I used a bunch of spare female pin headers to make the eight connectors |
| 4 | 4-pin connectors | |
| 2 | 5-wire jumper cables | I used cable housings and pre-wired raw jumper wires to make the four needed cables |
| 2 | 4-wire jumper cables | |
| 8 | jacks | banana jacks, 3.5mm mono jacks, or just long screws for alligator clips! |
| 1 | power connector | as appropriate for your system |
| 1 | box | what ever you want to mount all this in |



