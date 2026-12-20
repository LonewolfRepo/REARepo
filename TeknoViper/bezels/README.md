# Bezels

Start TeknoViper with `--bezels` to enable bezel artwork; bezels are disabled
by default. Artwork is shown only in fullscreen mode. Switching to windowed
mode with Alt+Enter hides it, and switching back to fullscreen restores it.
TeknoViper first looks in this directory for a PNG named after the selected
ROM set, such as `jpark3u.png`. If that file is absent or cannot be decoded,
it uses `default.png` when available.

The image is scaled to the full window and alpha-blended over the game. Leave
the gameplay area transparent and use opaque or translucent pixels for the
surrounding cabinet artwork.
