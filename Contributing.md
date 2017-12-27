OpenTK is a large project, comprising roughly 1 million lines of code and documentation. Help us improve OpenTK by contributing [bug reports](https://github.com/opentk/opentk/issues), code and [documentation](http://www.opentk.com/doc).

Contributing code
=================
1. Install git and a C# IDE (see requirements section below)
2. Fork the _develop_ branch of https://github.com/opentk/opentk
4. Commit your changes in small, incremental steps with clear descriptions
5. When ready, issue a Pull Request (PR) against the _develop_ branch of https://github.com/opentk/opentk

You can build without running StyleCop for faster builds by setting the environment variable `BuildWithStyleCop` to `false`. This is useful for faster iteration cycles while working but ensure you run StyleCop before starting a Pull Request to save having to fix it when the CI services check your code.

Best practices
==============
- **Do** make sure that any public APIs you add are [CLS-compliant](http://msdn.microsoft.com/en-us/library/bhc3fa7f%28v=vs.100%29.aspx) and follow the [Library Design Guidelines](http://msdn.microsoft.com/en-us/library/vstudio/ms229042%28v=vs.100%29.aspx). Consider filing a [bug report](https://github.com/opentk/opentk/issues) to discuss your intended changes first.
- **Do** document all public APIs that you add.
- **Do** use Visual Studio formatting for C# code: 4 space indentation, braces on newlines.
- **Do not** modify or remove public APIs in a way that could break existing applications.
- **Do not** insert tab characters or change indentation of existing code. This makes PRs more difficult to review.