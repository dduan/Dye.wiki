# OutputStream.StylingMethod

Dye may attempt to style text in a few ways. On Unix, this mayb be accomplished by inserting
additional [ANSI escape codes](https://en.wikipedia.org/wiki/ANSI_escape_code) surrounding the actual
text. On Windows, some console-specific API is used to control the output style. In addition, Dye can
detect the output is not a terminal and therefore avoid producing the escape sequences.

``` swift
public enum StylingMethod
```

All of these methods can be controlled by this option.

In addition, Dye respects the `NO_COLOR` [convention](no-color.org). If this environment variable
exists, styling is disabled.

## Inheritance

`Equatable`

## Enumeration Cases

### `auto`

Disable styling when the output device is not an terminal (e.g, Unix pipe). Otherwise use the
default methods to style terminal output.

``` swift
case auto
```

### `ansi`

Always output ANSI escape code. On Windows, this means the console API is invoked as well. Some
modern terminal simulators on Windows can render ANSI escape code properly. But Command Prompt,
notably, does not.

``` swift
case ansi
```

### `none`

Disable any attempt to render colors or style.

``` swift
case none
```
