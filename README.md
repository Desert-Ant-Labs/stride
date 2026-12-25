# Ant Stride

Precompiled, SHA-256-verified releases of the Ant Stride library, which the [Desert Ant Labs](https://desertant.com) command line tool uses to work on your files with local language models.

You do not need to clone or build this repository. Install [Desert-Ant-Labs/desert-ant-cli](https://github.com/Desert-Ant-Labs/desert-ant-cli). The matching library comes with version 1.4.0 and later.

## Start here

- **CLI:** [Desert-Ant-Labs/desert-ant-cli](https://github.com/Desert-Ant-Labs/desert-ant-cli)
- **Documentation:** [desertant.com/docs](https://desertant.com/docs)
- **Models:** [desertant.com/models](https://desertant.com/models) and [huggingface.co/desert-ant-labs](https://huggingface.co/desert-ant-labs)
- **Releases and checksums:** [GitHub Releases](https://github.com/Desert-Ant-Labs/stride/releases)

## Release assets

Precompiled archives are attached to each GitHub Release alongside `checksums.sha256` and are not checked into git:

- **macOS on Apple silicon:** `antstride-darwin-arm64.tar.gz` for macOS 14 and later
- **Linux:** `antstride-linux-x86_64.tar.gz` and `antstride-linux-arm64.tar.gz` for glibc 2.35 and later
- **Windows:** `antstride-windows-x86_64.zip`, which the Windows version of the command line tool does not use yet

Each archive holds the library, its C header, and the license.

## License

All release assets are licensed under the Desert Ant Labs Source-Available License: [https://license.desertant.com](https://license.desertant.com).
