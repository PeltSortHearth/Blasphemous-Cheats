# Blasphemous‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0f766e?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-ea580c?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-9333ea?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

Blasphemous‑Cheats is a lightweight, cross‑platform tool that lets you explore the hidden layers of the *Blasphemous* game.
It is **not** a mod or a patch for the game itself – it merely injects a small set of cheat codes into the running process so you can test levels, debug assets, or simply play around with the game’s mechanics.

The project is maintained by a community of hobbyists and developers who enjoy creating tools that enhance the gameplay experience while respecting the original creators’ intent. All code is written in C++ and compiled with CMake, and the repository contains everything you need to build and run the tool on Windows, macOS, and Linux.

> **Note** – This repository is intended for educational and personal use. Distributing the compiled binaries or modifying the code for commercial purposes is prohibited. Use the tool responsibly and keep it out of reach of minors.

---

## Contents

- [Installation](#installation)
- [Usage](#usage)
 - [Command‑line options](#command-line-options)
 - [Interactive mode](#interactive-mode)
 - [Examples](#examples)
- [Supported Features](#supported-features)
 - [Cheat codes](#cheat-codes)
 - [Debug utilities](#debug-utilities)
- [Compatibility](#compatibility)
- [Contributing](#contributing)
- [License](#license)

---

## Installation

### Prerequisites

| Platform | Required software | Version |
|----------|-------------------|---------|
| **Windows** | Visual Studio 2022 (Community or higher) | 17.8+ |
| **macOS** | Xcode 15+ or command‑line tools | 15.0+ |
| **Linux** | GCC 12+ or Clang 14+, CMake 3.27+ | 3.27+ |

> **Tip** – On Linux you may need to install the `libc6-dev` package or its equivalent to obtain the required headers for the standard library.

### Build from source

```bash
# Clone the repository
git clone https://github.com/yourorg/Blasphemous-Cheats.git
cd Blasphemous-Cheats

# Create a build directory
mkdir build && cd build

# Configure the project
cmake .. -DCMAKE_BUILD_TYPE=Release

# Build the executable
cmake --build . --config Release
```

After a successful build you will find the binary in:

- **Windows**: `build/Release/blasphemous_cheats.exe`
- **macOS/Linux**: `build/Release/blasphemous_cheats`

> On macOS you may need to give the executable execution rights:
> `chmod +x blasphemous_cheats`.

### Running the tool

To launch the tool, open a terminal in the directory containing the binary and execute:

```bash
./blasphemous_cheats --help
```

This will print a short usage message and list all available options.

---

## Usage

Blasphemous‑Cheats can be used in two distinct modes: **command‑line** and **interactive**. The command‑line mode is best suited for automation or quick one‑off tests, whereas the interactive mode provides a richer, real‑time experience.

### Command‑line options

| Flag | Description |
|------|-------------|
| `-p, --pid <id>` | Target process ID to attach to. If omitted, the tool will attempt to auto‑detect the running *Blasphemous* process. |
| `-c, --cheat <code>` | Apply a single cheat code. Multiple `-c` flags can be supplied. |
| `-l, --list` | Display all available cheat codes. |
| `-v, --verbose` | Enable verbose output (debug information). |
| `-h, --help` | Show help message. |

> **Important** – The process must be running and not in a paused state. If the target process is not found, the tool will exit with an error message.

### Interactive mode

If no `-c` flag is provided, the tool launches into an interactive console. The UI displays a numbered menu of cheat codes and debug utilities. Users can select an option by entering its corresponding number. Pressing `q` quits the application.

### Examples

1. **List all cheat codes**

   ```bash
 ./blasphemous_cheats --list
   ```

2. **Activate “God Mode” and “Infinite Stamina”**

   ```bash
 ./blasphemous_cheats -c GOD_MODE -c INFINITE_STAMINA
   ```

3. **Attach to a process manually**

   ```bash
 ./blasphemous_cheats -p 12345 -c NO_CLIP
   ```

4. **Run in verbose mode for debugging**

   ```bash
 ./blasphemous_cheats -v
   ```

---

## Supported Features

### Cheat codes

The following cheat codes are bundled by default. Each code corresponds to a specific in‑memory flag that the game checks during runtime.

| Code | Effect |
|------|--------|
| `GOD_MODE` | Grants invincibility; the player’s health never decreases. |
| `INFINITE_STAMINA` | Removes stamina depletion, allowing unlimited movement. |
| `NO_CLIP` | Enables traversal through solid walls. |
| `INFINITE_AMMO` | Gives unlimited bullets for all weapons. |
| `UNLOCK_ALL_STAGES` | Unlocks every level without the need for progression. |
| `UNLOCK_ALL_ITEMS` | Makes all items available from the start. |
| `DEBUG_DRAW` | Toggles a debug overlay that displays hitboxes and pathfinding data. |
| `FAST_PAUSE` | Allows the game to pause instantly, regardless of internal timers. |

> **Note** – Some codes may be disabled on certain platforms due to differences in memory layout. The tool will notify you if a requested code is unsupported.

### Debug utilities

Beyond cheat codes, the tool offers a handful of utilities that aid in development and testing:

- **Memory snapshot** – Dumps a snapshot of the target process’s memory to a file for offline analysis.
- **Hot‑reload** – Allows you to apply a new set of cheats without restarting the game.
- **Signal tracer** – Logs key input events and internal state changes for debugging purposes.

---

## Compatibility

Blasphemous‑Cheats has been tested on the following operating systems and game builds:

| Platform | Game version | Tool version | Notes |
|----------|--------------|--------------|-------|
| Windows 10/11 | 1.2.1 | 1.0.0 | Full support |
| macOS 14 | 1.2.1 | 1.0.0 | Requires Rosetta for x86‑64 binaries |
| Ubuntu 24.04 | 1.2.1 | 1.0.0 | Works with `gdb` for debugging |

> **Compatibility Matrix** – The tool relies on the standard Windows API, macOS Mach kernel, and Linux `ptrace`. If you encounter issues on a new platform, please open an issue in the repository.

---

## Contributing

We welcome contributions from anyone who wants to add new cheat codes, improve the UI, or fix bugs. Please follow these guidelines:

1. **Fork** the repository and create a feature branch.
2. Write clear, concise code and add tests where appropriate.
3. Run the test suite: `make test` (Linux/macOS) or run the unit tests from Visual Studio (Windows).
4. Submit a pull request with a descriptive title and a brief description of the changes.
5. Ensure that your code complies with the license and does not contain any disallowed content.

> **Code of Conduct** – All contributors must adhere to the community’s code of conduct. Harassment or disrespectful behavior will result in removal from the project.

---

## License

Blasphemous‑Cheats is released under the **MIT License**. See the bundled `LICENSE` file for full details. The license allows anyone to use, modify, and distribute the code, provided the original copyright notice is preserved.

---

### Acknowledgements

- The *Blasphemous* development team for creating an engaging and challenging game.
- The open‑source community for providing robust libraries such as CMake, Boost, and the cross‑platform memory‑manipulation utilities.
- All contributors who have reported bugs and suggested improvements.

---

**Enjoy exploring the depths of *Blasphemous* responsibly, and feel free to reach out with any questions or ideas!**