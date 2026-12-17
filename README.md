# coinomi-seed

Coinomi Seed Phrase Recovery is an offline toolkit for coinomi seed phrase checks, coinomi wallet recovery, and coinomi recovery phrase validation. It covers BIP39 format validation and batch scanning of local wallet backups and keys.

The release focuses on predictable local operation: clear command-line controls, a small configuration surface, and output that is easy to inspect after a run.

## Download

| System | Format | Release |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/coinomi-seed-win-x64.zip) |
| macOS | zip | [Download](../../releases/latest/download/coinomi-seed-macos-universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/coinomi-seed-linux-x86_64.tar.gz) |

Pick the archive that matches your operating system and unpack it into a local folder. The same feature set is available on all three platforms.

## Preview

<img src="assets/coinomi-seed-windows-ecbdf4.png" width="720" alt="coinomi-seed interface view">

The main workspace shows the current task, selected input, and status messages for a local run. Use it to confirm the job before inspecting detailed output.

## Features

- Check seed phrase backups against BIP39 format rules.
- Run offline wallet recovery checks on local inputs.
- Validate each recovery phrase word against the wordlist.
- Scan batches of local wallet backups and key files.
- Plain terminal output that works in local scripts.
- Offline-safe defaults with no hidden network dependency.
- Local configuration keeps each run reproducible.
- Readable summaries support quick verification.
- The same binary is available across desktop platforms.

## Getting Started

1. Download and extract the archive for your platform.
2. Open a terminal in the extracted folder.
3. Launch `coinomi-seed` with your local input or configuration path.
4. Review the status summary and saved output.
5. Consult [docs/quickstart.md](docs/quickstart.md) for a longer example.

A typical run stays inside the selected working directory. Keep inputs and outputs in separate folders so repeated runs remain easy to compare.

## Screenshots

| Input | Result |
| --- | --- |
| <img src="assets/coinomi-seed-linux-6523ab.png" width="240" alt="coinomi-seed run view"> | <img src="assets/coinomi-seed-macos-9b93d3.png" width="240" alt="coinomi-seed run view"> |
| <img src="assets/coinomi-seed-view1-6c8252.jpg" width="240" alt="coinomi-seed verification output"> |  |

The gallery shows the remaining platform views and the result screen produced by a completed run.

## Limitations

- Processes only local files and supplied text inputs.
- Format checks confirm structure rather than ownership.
- Keep recovered material in protected local storage.
- Inputs and outputs stay on the local machine.
- Review generated files before sharing or archiving them.
- Released under the MIT License; see [LICENSE](LICENSE).
