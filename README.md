# Warper downloads

Installers for [Warper](https://axionodmidfy.com/warper), the download manager.

| | File |
| --- | --- |
| macOS (Apple Silicon) | [Warper-arm64.dmg](Warper-arm64.dmg) |
| Windows 10 and 11 (64-bit) | [Warper-x64.msi](Warper-x64.msi) |

`Warper-x64.msi` is always the latest version; the website's download button links to it.
Each version is also kept under its own name, such as `Warper_0.6.0_x64_en-US.msi`.

To publish a new Windows version: add its `Warper_<version>_x64_en-US.msi`, copy it over
`Warper-x64.msi`, and commit both.

`Warper-arm64.dmg` is always the latest Mac version. To publish a new one: add its
`Warper_<version>_aarch64.dmg` and `.app.tar.gz`, copy the `.dmg` over `Warper-arm64.dmg`,
update `latest.json` (installed copies read it), and commit all of them.
