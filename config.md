# configuring guac

`guac` can be configured persistently through the configuration file, or transiently through the `:set` command (see [commands](https://github.com/jacobhenn/guac/wiki/commands)).

## configuration file

the configuration file is a [toml](https://toml.io) file. it is looked for in the path starting at the user's configuration directory, then under `guac`, then under `config.toml`. on different OSs, this will look like:
- Linux: `/home/alice/.config/guac/config.toml`
- macOS: `/Users/Alice/Library/Application Support/guac/config.toml`
- Windows: `C:\Users\Alice\AppData\Roaming\guac\config.toml`

### example configuration file

```toml
angle_measure = "deg"
radix = "hex"
precision = 7
```

# structure

- `struct Config`
    - `angle_measure: AngleMeasure` (see [angle measures](https://github.com/jacobhenn/guac/wiki/angle-measures))
    - `radix: Radix` (see [radices](https://github.com/jacobhenn/guac/wiki/radices#radix-names))
    - `precision: usize`: the number of digits to display after the radix point of approximate numbers