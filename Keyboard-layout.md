The keyboard is managed with [xkbcommon](https://xkbcommon.org/doc/current/).

It can either be configured via environment variables, or with a setting in the config.

The struct that can be injected via the config is [from the haskell bindings](http://hackage.haskell.org/package/xkbcommon-0.0.3/docs/Text-XkbCommon-Keymap.html#t:RMLVO).

With the config it's possible to set up different devices with different keymaps, for example:
```
    , wayUserconfXKBMap = \case
        "Ideazon Merc Stealth" -> RMLVO 
            { rules = Nothing
            , model = Nothing
            , layout = Just "de"
            , variant = Just ""
            , options = Just "caps:escape"
            }
        _ ->  RMLVO 
            { rules = Nothing
            , model = Nothing
            , layout = Just "us,de"
            , variant = Just "nodeadkeys"
            , options = Just "grp:alt_space_toggle,caps:escape"
            }
```
sets up my steelseries keyboard with a German layout and all other keyboards defaulting to us and allows me to toggle them between German and US with `[Alt]+[Space]`.
The keyboard name can be found either in the logs, or in `<FUSE>/input/devices/`

*Note:* The example requires `{-# LANGUAGE LambdaCase #-}` to work properly.