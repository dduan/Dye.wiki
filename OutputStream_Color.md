# OutputStream.Color

Color for the output text. Extended colors may be used with the `.ansi` value, such value will be
ignored when ANSI escape code is not used (default on Windows).

``` swift
public enum Color
```

Each of the first 8 color has an complimentary, *intense* version. The two maybe converted to each
other with `.intensified` and `.softened`.

## Initializers

### `init?(ansiValue:)`

Create a color from its corresponding ANSI code.

``` swift
public init?(ansiValue: UInt8)
```

## Enumeration Cases

### `black`

``` swift
case black
```

### `red`

``` swift
case red
```

### `green`

``` swift
case green
```

### `yellow`

``` swift
case yellow
```

### `blue`

``` swift
case blue
```

### `magenta`

``` swift
case magenta
```

### `cyan`

``` swift
case cyan
```

### `white`

``` swift
case white
```

### `intenseBlack`

``` swift
case intenseBlack
```

### `intenseRed`

``` swift
case intenseRed
```

### `intenseGreen`

``` swift
case intenseGreen
```

### `intenseYellow`

``` swift
case intenseYellow
```

### `intenseBlue`

``` swift
case intenseBlue
```

### `intenseMagenta`

``` swift
case intenseMagenta
```

### `intenseCyan`

``` swift
case intenseCyan
```

### `intenseWhite`

``` swift
case intenseWhite
```

### `ansi`

``` swift
case ansi(: UInt8)
```

## Properties

### `intensified`

Convert softened color (0-7) to its intense counterpart. If it's not 0-7, return the color
unchanged.

``` swift
var intensified: Color
```

### `softened`

Convert intense color (8-15) to its softened counterpart. If it's not 8-15, return the color
unchanged.

``` swift
var softened: Color
```

### `ansiValue`

``` swift
var ansiValue: UInt8
```
