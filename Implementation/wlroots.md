So [wlroots](https://github.com/swaywm/wlroots) is our compositor library.

This provides us with:
* The backends
  * drm/libinput
  * wayland
  * x11
  * headless
  * upcoming
* basic output layouts
* grouping of devices (mainly wlr_cursor)
* wayland protocol implementations
  * handles the core protocol stuff like `wl_output`/seats/a bunch of stuff
  * has the `xdg-shell` implementation
  * abstracts `xwayland` to the point we barely notice it's X
  * extension protocols
* abstraction over input devices (same interface on all backends)
* probably some things I forget

A **lot** of things are in `wlroots` and it's quite nice to have it.
It's implemented in C (which I know some will dislike), but the code disciplin and general quality is good.

Another point about things in `wlroots`: It will be shared between us, [sway](https://github.com/swaywm/sway), [way-cooler](https://github.com/way-cooler/way-cooler) and hopefully more in future, which should make it easier to share some utilities and build things compatible with each other.


### Alternatives
* libweston (I don't like it much)
* wlc (the sway people build wlroots because wlc is too limited)
* gtk/qt (I'm not even sure how exactly they would fit here)
* efl (or what the enlightenment thingy is called). I prefer working with smaller open source teams.