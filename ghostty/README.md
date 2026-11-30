Alynx's Ghostty configurations.
=================================

The default font size `14` is too small for macOS, create `~/.config/ghostty/local.ghostty` with the following contents to cover it:

```
# The default underline cursor is too thin on macOS.
adjust-cursor-thickness = 300%
font-size = 18
```
