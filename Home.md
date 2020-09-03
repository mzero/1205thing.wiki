# MicroController Control Voltage Thing

The MCCV thing is a simple microcontroller board based control voltage generator for analog modular synths. Rather than specific, fixed design, this project is a collection of materials for building your own.

## The first one I built

This summer I agreed to play a live set for [New York Modular Society](https://nyms.love)]'s Patchable 017 show. I decided I wanted to interface some MIDI drum pads to my Serge modular. So, I built this:

[[https://github.com/mzero/1205thing/blob/master/images/mzero/original.jpg|height=600px]]
<br>[full size](https://github.com/mzero/1205thing/blob/master/images/mzero/original.jpg)

* 4 control voltages out, 0 ~ +8V, ~2kHz max bandwidth
* 4 trigger outs, 0 ~ 8V
* Based on a Feather M0 board
* Optional display
* Programmable in C++ or Circuit Python
* I made it for Serge, but could easily be adapted for Eurorack.

[[https://github.com/mzero/1205thing/blob/master/images/mzero/sine-on-scope.jpg|height=400px]] 
[[https://github.com/mzero/1205thing/blob/master/images/mzero/taken-apart.jpg|height=400px]] [[https://github.com/mzero/1205thing/blob/master/images/mzero/patched.jpg|height=400px]]
<br>[full size](https://github.com/mzero/1205thing/blob/master/images/mzero/sine-on-scope.jpg) • 
[full size](https://github.com/mzero/1205thing/blob/master/images/mzero/taken-apart.jpg) • 
[full size](https://github.com/mzero/1205thing/blob/master/images/mzero/patched.jpg)

## What's here

This repo and wiki contain information so that you can make your own MCCV thing.

* [Design](Design)
* [Schematic](Schematic)
* [Layout](Layout)
* [Parts](Parts)
* [Building](Building)
* [Code](Code)

## Workshop

In September of 2020, I'm leading virtual Workshop to make these. See the [Workshop](Workshop) page for details.

## Thanks

I could not have made this thing with the generous help of these others:

* [Thea Flowers](https://thea.codes/) for careful explanations and her open hardware designs at [Winterbloom](https://winterbloom.com/)
* [Tom Whitwell](https://medium.com/@tomwhitwell) for numerous pointers and tips, and his open hardware designs at [Music Thing Modular](https://musicthing.co.uk/)
* [denki oto](https://www.instagram.com/denki_oto/), [John Park](https://www.instagram.com/johnedgarpark/), [Tod Kurt](https://todbot.com/blog/), & [CedarGrove](https://twitter.com/cedargrovemakr) for discussions, encouragement, and companionship on the (virtual) road

Of the many on-line resources I used along the way, two stand out:

* [Adafruit](https://www.adafruit.com/) - for not only making great parts to hack with, but having them all open source and open hardware, and putting the extra effort to host and foster an incredibly supportive, positive community of hackers.
* [Mutable Instruments](https://mutable-instruments.net/) - for leading by example and showing that it is possible to produce beautifully designed electronic music instruments, and doing so with a long standing commitment to open source, open hardware, and community.
