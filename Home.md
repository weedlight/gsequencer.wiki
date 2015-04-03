# Advanced Gtk+ Sequencer Libraries & GSequencer
Advanced Gtk+ Sequencer is intended to use for music composition. It features a piano roll, as well a synth, matrix editor, drum machine, soundfont2 player, mixer and an output panel.
It's designed to be highly configurable, you may add effects to its effect chain, add or remove audio channels/pads.
You may set up a fully functional network of engines, therefore exists a link editor for linking audio lines.
In conjunction with `gsequencer` you need a realtime kernel and alsa support. `gsequencer` uses conditional locks to keep several threads in sync that's why you need at least a preemptible kernel.

* [[Compile and run GSequencer|compile]]
* [[Plugins LADSPA & lv2|plugins]]
* [[Developer's information|developers]]
* [[User's information|users]]
* [[GNU/Linux Distributions|distributions]]
* [[Testing cheatsheet|testing]]

## Releases

* [ags-devel-master](https://github.com/weedlight/ags-devel/archive/master.zip)
* [ags-0.4.2](http://weedlight.github.io/ags-devel/downloads/ags-0.4.2-44.tar.bz2) (stable)
* [ags-0.4.1](http://weedlight.github.io/ags-devel/downloads/ags-0.4.1.tar.bz2)
* [ags-0.4.0](http://weedlight.github.io/ags-devel/downloads/ags-0.4.0.tar.bz2)

![GSequencer screenshot](http://weedlight.github.io/ags-devel/images/screenshots/ags-0_4_2-16.png width=600)