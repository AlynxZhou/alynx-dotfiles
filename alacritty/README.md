Alynx's alacritty configurations.
=================================

Generally nothing special, but One Dark theme, and `Ctrl+Shift+T` to `SpawnNewInstance`.

The YAML configurations is deprecated, use the TOML configurations now.

The default font size `14` is too small for macOS, create `~/.config/alacritty/local.toml` with the following contents to cover it:

```toml
[font]
size = 18
```
