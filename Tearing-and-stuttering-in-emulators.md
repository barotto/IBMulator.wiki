A multithreaded emulator has multiple sources of screen tearing and stuttering.

By multithreaded I mean an emulator that has at least 2 main threads: a machine
emulation thread (CPU and I/O devices - VGA, disk interfaces, etc.) and a
GUI thread (the main user interface). It can have other workers (e.g. for audio
rendering) or sub-threads (multithreaded CPU and/or devices), but for the sake
of this discussion I'll consider only the main 2.

### Emulation related screen tearing

This kind of screen tearing is caused when the emulation and GUI threads are
de-synchronized, the VGA device is emulated with a per-scanline method, and the
VGA image buffer is displayed directly by the GUI.

This kind of tearing can be fixed with an intermediate buffer that is updated
by the emulation thread only after the VGA image is fully rendered. This will
add some latency.

[[images/tearing.png]]

This method can be enabled in IBMulator with the `[program]:double_buffer` ini option.

Another approach would be synchronizing the emulation and GUI threads and
update the VGA image only at display end, when it's fully rendered. This method
could introduce other problems that manifest themselves with lag and stuttering.

Thread synchronization can be enabled in IBMulator with the `[program]:threads_sync`
ini option, which is deprecated in favor of `[program]:double_buffer`.

Yet another "solution" would be using a per-frame VGA rendering algorithm, where
the full image is rendered only at display end, but many DOS games and demos
that depend on scanline effects would have graphical glitches.
Currently IBMulator employs a per-scanline rendering method for every video mode
below 480p.

### Monitor related screen tearing

This is a desynchronization between the GUI thread and the host video subsystem.
It happens when the GUI updates the VGA video frame and your monitor is still
displaying the previous one. This is the common case of tearing and it can
affect every program, not just emulators.

Usually this is not a problem, at least for windowed programs, as the O.S.
compositor is v-synched and/or triple-buffered.

Some O.S. disable v-sync and/or triple-buffering when the program is put in full
screen mode, so you can potentially suffer from screen tearing, unless you
explicitly enable v-sync in the program's options.

V-sync can be enabled in IBMulator with the `[program]:vsync` ini option.
When enabled it will add input latency.

With a sufficiently high frame rate (thousands of FPS) screen tearing amount
(the distance between two frames) is almost always less than a pixel and so
invisible.

A possible definitive and optimal solution would be using an Adaptive Sync
monitor. Unfortunately I can't verify nor implement this solution in IBMulator
as I don't possess an Adaptive Sync monitor at this time.

### Video stuttering

This happens when your monitor refresh rate is different from the emulated VGA
refresh rate, which is almost always the case.

It can be mitigated by a multi-buffered approach with some kind of frame
blending, which is generally the technique used by video players. Unfortunately
this method is difficult to use on real-time interactive applications like
emulators as it would introduce lag.

The only real solution would be an Adaptive Sync monitor. Unfortunately I don't
have such a monitor so I can't implement this solution in IBMulator.

### Input stuttering

This is something I'm still investigating. Under Windows 10 the mouse pointer
in the guest OS has jerky movements, while under Linux it's smooth as silk.
Current hypotheses: events flooding and/or Windows collapsing mouse motion
events in the event queue if the program doesn't process them fast enough.