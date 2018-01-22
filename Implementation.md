# Dependencies
* [wlroots](https://github.com/swaywm/wlroots) via [hsroots](https://github.com/swaywm/hsroots)
* wayland (duh)
* xkbcommon
* [libinput](https://github.com/ongy/libinput)
* Fuse (optional, [official] IPC implementation)

## hsroots
`hsroots` is a very thing wrapper around `wlroots`. Written by the initiator of `waymonad`.
It exposes `wlroots` functionality as close to the C api as reasonable, most pointers stay pointers, enums/bitfields are marshaled. Structs that make sense to marshal are usually marshaled in both directions to guarantee interop with other libraries written for the wlroots-api.

## libinput
All that was said about `hsroots` can also be said about the `libinput` package.

# Implementation
Most `waymonad` lives in the `Way` Monad.
It's a `MonadReader` over a huge struct keeping config and state.
The state is kept in `IORef`s inside said struct. This allows to go into/execute from callbacks to C without any major hassle around a `MonadState` state that has to be stored and reread and is just annoying.

The modules under `WayUtil` should provide a decently sane view of functionality that hides most of it.
The implementation of those is somewhat ugly, but we are a giant state machine in essence.