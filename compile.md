## Compile the source code into binaries
In order to run `gsequencer` you need to compile the source code. Since there exists no binary distribution, yet.

### Advanced Gtk+ Sequencer 0.4.0, 0.4.1 & 0.4.2

    ./configure
    make ags
    ./ags

### Advanced Gtk+ Sequencer 0.4.3

    ./configure
    make
    ./gsequencer

### Dependencies of GSequencer
Below are the dependencies of `ags` listed as well as the link to it's project homepage. Note, please download the most recent stable versions of Gtk+ related libraries, because `ags` needs it.

* gmp: [Gnu MP Bignum](http://gmplib.org/)
* libasound2: [ALSA](http://alsa-project.org)
* ladspa-sdk: [LADSPA](http://www.ladspa.org)
* lv2: [Lv2](http://www.lv2plug.in)
* libsndfile1: [Sndfile-1](http://www.mega-nerd.com/libsndfile/)
* libinstpatch1: [Instpatch-1](http://www.swamiproject.org)
* libxml2: [Gnome XML-2](http://www.gnome.org)
* libuuid: [Universaly Unique Identifier](http://www.sourceforge.net/p/libuuid/)
* libglib-2.x: [GLib-2](http://www.gtk.org)
* libgobject-2.x: [GObject-2](http://www.gtk.org)
* libgdk-2.x: [Gdk-2](http://www.gtk.org)
* libcairo-2.x: [Cairo-2](http://www.cairographics.org/)
* libgtk-2.x: [Gtk-2](http://www.gtk.org)
* libxmlrpc-c: [XMLRPC-C](http://xmlrpc-c.sourceforge.net)

You probably want to download `pkg-config`, `gcc` and `make`, too. Note, there are some nested functions, which is a GNU extension to the C Programming language.

You may consider [blogspot article](http://advancedgtksequencer.blogspot.ch/) for a in depth view of installing dependencies.