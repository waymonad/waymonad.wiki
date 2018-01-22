If you've come here and are not familiar with xmonad this is probably the page for you.

First of all, let me name the others:
* sway
* way-cooler
* orbital

## automation vs. manual setup
`waymonad` is geared towards automation.
The window manager (which in our case is integrated into the compositor) should manage the windows, not you.
The core provides a rather simple interaction model, which has been used in xmonad to provide a variety of capabilities in xmonad.
Most common usecases should be easy-ish to automate in waymonad to not need intricate interactive window management functions during usage.

## library vs. binary
`waymonad` inherits this approach from `xmonad`. And like `xmonad` the main configuration is done in a Haskell file.
While this has the disadvantage of pulling GHC as runtime dependency (well, configuration time so it could be outsourced) it is insanly powerful.

* I don't need to write a parser :)
* I don't need to generate error messages (though GHC is cryptic if you aren't used to Haskell)
* It is turing complete
* The optimizer can run on your config
* **You** can automate whatever you want to
* etc.

Also in waymonad it is possible to swap the core state structure, which should allow for different interaction models. (I want to try and implement tag based at some point).

My goal is to provide a simple plaintext based config that can set up outputs and configure input devices to test out waymonad, but the main configuration should be in the library usage style.