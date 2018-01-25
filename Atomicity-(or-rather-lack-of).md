# Atomicity

So one of the ideas in wayland is "every frame is perfect". For this purpose most properties on the `xdg-shell` are double buffered and will only be set when a new image is set etc.

Sadly, there's more than just window atomicity to think about in our context. E.g. `rootston` (and probably most stacking compositors) work with a view-local atomicity model. Moving and resizing it will be synchronised per window.

In the tiling world, per-window atomicity won't work, because resizing a window will (usually) force another window to resize as well.
`sway` will (afaik) go with atomicity on a (sub)-tree level.

Sadly that's not possible in `waymonad`. (At the current time) I'm limited to either none, or per-output atomicity constraints.
And to be honest, I'm not the biggest fan of the implications that keeping per-output atomic state implies.

The way that `waymonad` deals with clients being "slow" with their resize, is to force-scale them into thei layout box (keeping ratio).

## What does this mean?
* Different windows on the same output may be done resizing at different times
* Windows that are resized may first get the forced resize (on old ratio) and then resize themselves
* Every frame will have the most current version of a window
