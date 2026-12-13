<p align="center">
    <img src="docs/sborders-banner.png" alt="sborders" width="600">
</p>

# sborders

Window borders for macOS.

`sborders` draws configurable borders around application windows, follows focus and window movement, and reloads JSONC configuration while running. It works alongside any macOS window manager.

## Requirements

- macOS 26 or later
- Apple silicon for Homebrew installs
- Swift 6.4 or later when building from source

The default focus mode does not request Accessibility permission; the optional `accessibility` focus mode requires it. `sborders` uses private macOS APIs that may change between releases.

## Quick start

```sh
brew tap starkwm/formulae
brew install starkwm/formulae/sborders
brew services start sborders
```

The default border is four points wide, with a light active colour and transparent inactive colour. Create `~/.config/sborders/config.jsonc` to customise it:

```jsonc
{
  "width": 4,
  "activeColor": "#89B4FA",
  "inactiveColor": "#45475A80"
}
```

Start with `--config` to use another file. See [getting started](docs/getting-started.md) for source builds and configuration paths, or [development](docs/development.md) for the current validation record and private API limitations.

## Documentation

Read the docs on [stark.software/sborders](https://stark.software/sborders/) or browse the [documentation index](docs/index.md).

- [Getting started](docs/getting-started.md): requirements, installation, startup, and permissions.
- [Configuration](docs/configuration.md): settings, precedence, and reload behaviour.
- [Command line](docs/cli.md): daemon control and queries.
- [Development and validation](docs/development.md): structure, tests, and known limitations.
- [Sample configuration](examples/sample/config.jsonc): annotated example configuration.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
