# Contributing

Thanks for helping! These projects are small, free macOS apps, and every bug report, translation fix and pull request makes them better.

## Reporting bugs and ideas

Open an issue in the app's repository and pick a template. For bugs, include the app version, your macOS version and the steps to reproduce. Please crop anything private out of screenshots and logs.

## Building

The apps are plain Objective-C and Cocoa, built without an Xcode project. You only need the Xcode Command Line Tools:

```bash
xcode-select --install
git clone https://github.com/tikacrazy/<app>.git
cd <app>
make run        # build and launch from the build folder
make install    # build and install to /Applications
```

## Pull requests

- Keep each pull request focused on one change, and describe what it does and how you tested it.
- Match the style of the surrounding code: Objective-C with ARC, four-space indent, no third-party dependencies.
- Make sure `make` builds with no warnings.
- Put user-facing text in `L(@"English text")` and add the translation to `Resources/vi.lproj/Localizable.strings` if you can. Other languages can be left for translators.
- Add a line under `## [Unreleased]` in `CHANGELOG.md` for anything users will notice.

## Translations

Translations live in `Resources/<language>.lproj/Localizable.strings`. Some languages were machine-assisted, so fixes from native speakers are especially welcome: edit the file and open a pull request, or open a "Translation fix" issue.

To add a new language, copy another language folder (for example `Resources/vi.lproj`) to `Resources/<code>.lproj`, translate the values (keep `%@` and `%lu` placeholders), and add the code to `CFBundleLocalizations` in `Info.plist`.

## Code of conduct

Be kind and assume good intent. Harassment or personal attacks are not welcome.
