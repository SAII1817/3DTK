# Contributing to 3DTK

Thank you for helping improve 3DTK. Bug reports, fixes, documentation and new
features are all welcome.

## Before you start

- Read the [README](README.md) and the [installation guide](INSTALL.md).
- Search the existing issues so that you do not report something twice.
- Check [know_issues.txt](know_issues.txt) for known problems.
- For a large change, open an issue first to discuss the approach.

## Reporting a bug

Open a bug report and include your operating system, compiler and Boost
versions, the exact command you ran, and the full error output.

## Making a change

1. Fork the repository and clone your fork.
2. Create a branch: `git switch -c short-description`
3. Build the project: `make`
4. Run the tests: `ctest --test-dir .build --output-on-failure`
5. Format changed C/C++ lines according to `.clang-format`.
6. Commit with a message that says what changed and why.
7. Push your branch and open a pull request against `main`.

Keep each pull request to one topic, and update the documentation when
behaviour changes.

## License

3DTK is released under the GPLv3. See [LICENSING](LICENSING), which also lists
bundled libraries with their own licenses. By contributing, you agree that your
contribution is released under the project's license.

## Behaviour

Everyone taking part is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).
