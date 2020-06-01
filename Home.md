# Types

  - [OutputStream](/OutputStream):
    `OutputStream` is the primary interface for styles of your text output in terminal applications. It holds
    states for upcoming outputs, as well as those needed to restore to the terminal to its original state (in
    stateful terminal simulators such as CMD.EXE on Windows).
  - [OutputStream.StylingMethod](/OutputStream_StylingMethod):
    Dye may attempt to style text in a few ways. On Unix, this mayb be accomplished by inserting
    additional [ANSI escape codes](https://en.wikipedia.org/wiki/ANSI_escape_code) surrounding the actual
    text. On Windows, some console-specific API is used to control the output style. In addition, Dye can
    detect the output is not a terminal and therefore avoid producing the escape sequences.
  - [OutputStream.Color](/OutputStream_Color):
    Color for the output text. Extended colors may be used with the `.ansi` value, such value will be
    ignored when ANSI escape code is not used (default on Windows).
  - [OutputStream.Colors](/OutputStream_Colors):
    Two colors, representing the foreground and background.
  - [OutputStream.Style](/OutputStream_Style)
  - [OutputStream.StyleSegment](/OutputStream_StyleSegment)
