# OutputStream

`OutputStream` is the primary interface for styles of your text output in terminal applications. It holds
states for upcoming outputs, as well as those needed to restore to the terminal to its original state (in
stateful terminal simulators such as CMD.EXE on Windows).

``` swift
public struct OutputStream: TextOutputStream
```

`OutputStream` conforms to `Swift.TextOutputStream`, which works with Swift's `print` function:

``` swift
var outputStream = OutputStream.standardOutput()
print("Hello, ", &outputStream)
```

To make the upcoming text in red, and bold text in the terminal, for example, do this:

``` swift
outputStream.color.foreground = .red
outputStream.style = .bold
print("world", to: &outputStream) // "world" will be in red and bold text.
```

When you need to restore the output to the original style, use `OutputStream.clear()`. This is important
to not leave some terminal apps in the style your app last used, after it exits:

``` swift
outputStream.clear()
print("!") // this will be in the old style before `outputStream` was created.
```

There's also another, more streamlined way to pair segments of output with different styles. The following
code accomplishes the same thing as previous examples.

``` swift
outputStream.write(
    ("Hello, ", []),
    ("world", [.foreground(.red), .style(.bold)]),
)
print("!") // note we don't need to manually clear the terminal with this API.
```

## Inheritance

`TextOutputStream`

## Initializers

### `init(file:color:style:)`

``` swift
private init(file: NativeFileHandle, color: Colors, style: Style)
```

## Properties

### `stylingMethod`

Whether to disable styling automatically, always emit ANSI escape codes, or disable styling always.
Read documentation for `StylingMethod` to learn more.

``` swift
var stylingMethod: StylingMethod
```

### `style`

Attributes of the text other than colors. Such as bold/italic text, underline, etc. Many styles can be
composed as this value is an `OptionSet`. Whether a style gets rendered is up to the terminal
simulator's settings and implementation.

``` swift
var style: Style
```

### `color`

Colors for the upcoming text output. Foreground color is the color of the text itself. Background
color is the color for the space behind the text.

``` swift
var color: Colors
```

### `file`

``` swift
var file: NativeFileHandle
```

### `colorStorage`

``` swift
var colorStorage
```

### `styleStorage`

``` swift
var styleStorage
```

### `requiresStyleFlushNextTime`

``` swift
var requiresStyleFlushNextTime
```

### `originalConsoleAttributes`

<dl>
<dt><code>os(Windows)</code></dt>
<dd>

``` swift
let originalConsoleAttributes: WORD
```

</dd>
</dl>

### `isNoColorVariableSet`

``` swift
let isNoColorVariableSet: Bool
```

### `shouldOutputANSI`

``` swift
var shouldOutputANSI: Bool
```

### `ansi`

``` swift
var ansi: String
```

## Methods

### `standardError(foregroundColor:backgroundColor:style:)`

Create a stream that writes to stderr.

``` swift
public static func standardError(foregroundColor: Color? = nil, backgroundColor: Color? = nil, style: Style = Style(rawValue: 0)) -> OutputStream
```

#### Parameters

  - foregroundColor: - foregroundColor: the color for the upcoming text output.
  - backgroundColor: - backgroundColor: the background color for the upcoming text output.
  - style: - style: other styles you want to apply to text output. This has no effect for for some older termial simulators on Windows, such as CMD.EXE

#### Returns

A stream for stderr.

### `standardOutput(foregroundColor:backgroundColor:style:)`

Create a stream that writes to stdout.

``` swift
public static func standardOutput(foregroundColor: Color? = nil, backgroundColor: Color? = nil, style: Style = Style(rawValue: 0)) -> OutputStream
```

#### Parameters

  - foregroundColor: - foregroundColor: the color for the upcoming text output.
  - backgroundColor: - backgroundColor: the background color for the upcoming text output.
  - style: - style: other styles you want to apply to text output. This has no effect for for some older termial simulators on Windows, such as CMD.EXE

#### Returns

A stream for stdout.

### `write(_:)`

Produce text output in the stream. This is required to conform to `TextOutputStream`.

``` swift
public mutating func write(_ string: String)
```

#### Parameters

  - string: - string: the text to produce in the stream.

### `clear()`

Reset the stream to the state prior to creation of this instance, restoring the colors and style of
text.

``` swift
public mutating func clear()
```

### `write(_:)`

Output segements of text paired with desired colors and styles for each.

``` swift
public mutating func write(_ segments: (String, [StyleSegment]))
```

#### Parameters

  - segments: - segments: list of text-style pairs to output.

### `write(_:)`

Output segements of text paired with desired colors and styles for each.

``` swift
public mutating func write(_ segments: [(String, [StyleSegment])])
```

#### Parameters

  - segments: - segments: list of text-style pairs to output.
