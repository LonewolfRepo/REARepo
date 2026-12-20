# Custom crosshairs

Shooting games look for `P1.png` and `P2.png` in this directory. Replace
either file with a transparent PNG to customize that player's sight. Images
are centred on the exact gun coordinate and scaled consistently across 1x,
2x, 4x, and 8x internal resolutions.

If a player image is absent or cannot be decoded, TeknoViper uses its built-in
red P1 or blue P2 crosshair. Use `--no-crosshairs`, or disable **Crosshairs**
in the TeknoParrotUI game settings, to hide both built-in and custom sights.

Each player's crosshair starts hidden, appears when that player's gun moves or
one of its gun buttons changes, and hides again after five seconds without a
change. The two players are tracked independently, so an unused P2 gun does not
leave its crosshair on screen. This behavior is enabled by default; use
`--no-crosshair-autohide` to keep crosshairs visible, or
`--crosshair-autohide` to explicitly enable it.
