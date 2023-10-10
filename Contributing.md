> October 2023: The information below is out of date. For now, please refer to the [`contributing.md`](https://github.com/opentk/opentk/blob/master/CONTRIBUTING.md) document in the repository for more current guidelines.

OpenTK is a large project, comprising roughly 1 million lines of code and documentation. Help us improve OpenTK by contributing [bug reports](https://github.com/opentk/opentk/issues), code and [documentation](http://www.opentk.com/doc).

Contributing code
=================
1. Install git and a C# IDE (see requirements section below)
2. Fork the _develop_ branch of https://github.com/opentk/opentk
4. Commit your changes in small, incremental steps with clear descriptions
5. When ready, issue a Pull Request (PR) against the _develop_ branch of https://github.com/opentk/opentk

Best practices
==============
- **Do** make sure that any public APIs you add follow the [Library Design Guidelines](http://msdn.microsoft.com/en-us/library/vstudio/ms229042%28v=vs.100%29.aspx). Consider filing a [bug report](https://github.com/opentk/opentk/issues) to discuss your intended changes first.
- **Do** document all public APIs that you add.
- **Do** use Visual Studio formatting for C# code: 4 space indentation, braces on newlines.
- **Do not** modify or remove public APIs in a way that could break existing applications.
- **Do not** insert tab characters or change indentation of existing code. This makes PRs more difficult to review.