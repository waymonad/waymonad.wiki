I've you have come from xmonad this page is for you.

# Advantages
* wayland :) (or rather: no more X)
* We can show windows multiple times (Proxy/Multi-view)
* We can remap input
* We can do silly things (force scale, overlay?, warp?) with windows

# Differences
* We have to provide IPC interfaces the X server provided so far
  * output locations/modes etc.
  * input configuration
  * input map configurations

# Downsides
* No more restart in current session (this is a wayland restriction)
## From dev point of view
* We need to implement significantly more stuff, because every input/output operation has to be handled in waymonad.