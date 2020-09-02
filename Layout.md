This layout uses a Featherwing Doubler to allow the microcontroller and optional display to be socketed - so you can remove or replace them as your needs and projects change. The "perma-proto" board holds the op-amps to bring the voltages up to analog synth levels, and to isolate the MCU from the +12V logic.

You could easily just make all this on a larger breadboard, if you want to experiment first.

* Note carefully the orientation of the "perma-proto" board (or your breadboard): The orientation shown here allows all the short grey wires to just be bare metal: I use the clipped legs off resistors!

* The 45° angled resistors are really just resistors stood up on end, but Fritzing doesn't have an option for that.  See the photo of [my build](https://github.com/mzero/1205thing/blob/master/images/mzero/taken-apart.jpg) for how I placed them.

* The long grey wires on the doubler unit are really just the long legs of the capacitors, and are on the underside of the board. I just lay them along the holes and solder them down where they touch the resistors and the connector.

* The connectors are just female pin headers with the legs bent 90°. You can clip them to the right number of positions with a small snips.

* I wired -12V to the board, even though the circuit doesn't use it. I already had a 3 wire power connector from my synth's PSU and I didn't want to leave it just hanging in space.


[[https://github.com/mzero/1205thing/raw/master/images/build/breadboard.png|width=600]]
<br>[pdf](https://github.com/mzero/1205thing/raw/master/images/build/breadboard.pdf) • [full size png](https://github.com/mzero/1205thing/raw/master/images/build/breadboard.png)