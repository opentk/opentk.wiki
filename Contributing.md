OpenTK is a large project, comprising roughly 1 million lines of code and documentation. Help us improve OpenTK by contributing [bug reports](https://github.com/opentk/opentk/issues), code and [documentation](http://www.opentk.com/doc).

Contributing code
=================
0. Install git and a C# IDE (see requirements section below)
1. Fork the *develop* branch of https://github.com/opentk/opentk
2. Commit your changes in small, incremental steps with clear descriptions
3. When ready, issue a Pull Request (PR) against the develop branch of https://github.com/opentk/opentk

- Do make sure that any public APIs you add are [CLS-compliant](http://msdn.microsoft.com/en-us/library/vstudio/bhc3fa7f(v=vs.100).aspx) and follow the [Library Design Guidelines](http://msdn.microsoft.com/en-us/library/vstudio/ms229042(v=vs.100).aspx). Consider filing a [bug report](https://github.com/opentk/opentk/issues) to discuss your intended changes first.
- Do document all public APIs that you add.
- Do use Visual Studio formatting for C# code: 4 space indentation, braces on newlines.
- Do not modify or remove public APIs in a way that could break existing applications.
- Do not insert tab characters and do not change indentation of existing code. This makes merges more difficult.