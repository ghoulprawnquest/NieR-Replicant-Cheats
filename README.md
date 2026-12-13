# NieR Replicant Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-d97706?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-4f46e5?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0891b2?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-65a30d?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

*An open‑source toolkit that assists players of **NieR Replicant ver.1.22474487139…** in customizing their play‑through experience.*

---

## Table of Contents

1. [Overview](#overview)
2. [Getting Started – Installation Guide](#getting-started---installation-guide)
3. [How to Use the Toolkit – Practical Examples](#how-to-use-the-toolkit---practical-examples)
4. [Configuration Options – Full Reference Table](#configuration-options---full-reference-table)
5. [Supported Platforms & Compatibility Matrix](#supported-platforms--compatibility-matrix)
6. [Contributing to the Project](#contributing-to-the-project)
7. [License & Legal Information](#license--legal-information)
8. [Contact & Community Resources](#contact--community-resources)

---

## Overview

The **NieR Replicant Cheats** repository hosts a collection of scripts, data files, and helper utilities that enable players to modify in‑game values such as character statistics, inventory contents, and event triggers. The project is built with a strong emphasis on transparency, safety, and community collaboration. All modifications are performed through the game’s own save‑file format, meaning that no memory editing or external process injection is required.

Key goals of the toolkit:

- **Reliability** – Each feature is tested against the latest official build of the game.
- **Extensibility** – The codebase follows a modular pattern, allowing developers to add new data manipulators with minimal friction.
- **User‑friendliness** – Both command‑line enthusiasts and players who prefer a graphical interface will find clear documentation and sensible defaults.

The repository is licensed under the permissive MIT license, encouraging reuse in personal projects, fan‑made tools, or educational material.

---

## Getting Started – Installation Guide

Below is a step‑by‑step walkthrough for preparing the toolkit on Windows, macOS, and Linux. The instructions assume a basic familiarity with a terminal or command prompt.

### 1. Prerequisites

| Component | Minimum Version | Why it matters |
|-----------|----------------|----------------|
| **Python** | 3.10 or newer | The core scripts are written in Python and rely on modern language features. |
| **Git** | 2.30+ | Required for cloning the repository and applying future updates. |
| **7‑Zip** (optional) | 19.00+ | Helpful for extracting the official game archive when testing on a fresh install. |

> **Note:** The toolkit does **not** depend on any proprietary libraries. All third‑party packages are available from the Python Package Index (PyPI).

### 2. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/yourusername/NieR-Replicant-Cheats.git
cd NieR-Replicant-Cheats
```

If you prefer to download a ZIP archive, extract it to a location of your choice and navigate into the folder.

### 3. Create a Virtual Environment

Isolating dependencies prevents version clashes with other Python projects.

```bash
python -m venv .venv
# Activate the environment
# Windows
.\.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

### 4. Install Required Packages

```bash
pip install -r requirements.txt
```

The `requirements.txt` file pins the exact versions of `pyyaml`, `construct`, and `tabulate` that have been validated with the current codebase.

### 5. Verify the Installation

Run the built‑in self‑test to confirm everything is operational:

```bash
python -m nierreplicant.tests --quick
```

You should see a summary indicating **0 failures**. If any errors appear, double‑check the Python version and that the virtual environment is active.

---

## How to Use the Toolkit — Practical Examples

The toolkit offers three primary entry points: a command‑line interface (`nrc-cli`), a simple GUI (`nrc-gui`), and a Python API for developers. Below are illustrative use‑cases for each.

### Example 1 – Adjusting Player Stats via CLI

Suppose you want to raise the protagonist’s **Strength** from 12 to 30.

```bash
nrc-cli edit --save "C:\Users\Alice\Documents\My Games\NieR Replicant\save001.dat" \
    --set "player.stats.strength=30"
```

The command reads the specified save file, updates the value, and writes a backup (`save001.dat.bak`) before overwriting the original.

### Example 2 – Adding Items to the Inventory with the GUI

1. Launch the graphical front‑end:

   ```bash
 nrc-gui
   ```

2. Click **Open Save**, navigate to your `saveXXX.dat`, and confirm the file loads.
3. In the **Inventory** tab, use the **Add Item** button, select “**White Tablet**” from the dropdown, and specify a quantity of **999**.
4. Press **Apply Changes**; the program will automatically back up the save file and inject the new data.

### Example 3 – Scripting Bulk Changes with the Python API

For advanced users, the library can be imported into a custom script:

```python
from nierreplicant import SaveFile, modifiers

# Load a save
save = SaveFile.load(r"C:\Games\NieR\save002.dat")

# Apply a batch of modifications
modifiers.set_player_level(save, 99)
modifiers.unlock_all_weapons(save)
modifiers.grant_all_ending_flags(save)

# Persist the changes
save.save(backup=True)
```

The API abstracts the binary layout, offering high‑level functions that are safe and reversible.

---

## Configuration Options — Full Reference Table

The toolkit’s behaviour can be tweaked through a YAML configuration file (`config.yaml`). If the file is absent, default values are used. Below is a comprehensive list of supported keys, their data types, accepted ranges, and a brief description.

| Key | Type | Default | Valid Range / Values | Description |
|-----|------|---------|----------------------|-------------|
| `backup.enabled` | Boolean | `true` | `true` / `false` | Determines whether a `.bak` copy of the save file is created before any write operation. |
| `backup.directory` | String (path) | `"./backups"` | Any writable directory | Destination folder for backup files. |
| `log.level` | String | `"INFO"` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` | Controls the verbosity of the internal logger. |
| `cli.prompt` | Boolean | `true` | `true` / `false` | When `true`, the CLI will ask for confirmation before overwriting a save. |
| `gui.theme` | String | `"dark"` | `dark`, `light`, `system` | Sets the colour scheme of the graphical interface. |
| `api.strict_mode` | Boolean | `false` | `true` / `false` | In strict mode, the API validates every field against the official schema and raises an exception on mismatch. |
| `export.format` | String | `"json"` | `json`, `yaml`, `toml` | Determines the format used when exporting a save snapshot for external analysis. |
| `max_item_quantity` | Integer | `9999` | 1 – 99999 | Upper bound enforced when adding items through the GUI or CLI. |
| `auto_update.check` | Boolean | `true` | `true` / `false` | Enables automatic checks for new releases on GitHub. |
| `auto_update.interval_days` | Integer | `7` | 1 – 30 | Frequency (in days) of the auto‑update check. |

To edit the configuration, simply open `config.yaml` in your favourite text editor, adjust the desired keys, and save. The toolkit reads the file on each launch, so changes take effect immediately.

---

## Supported Platforms & Compatibility Matrix

| Operating System | Minimum Version | Tested Python | Remarks |
|------------------|-----------------|---------------|---------|
| **Windows 10** (64‑bit) | 1903 | 3.10 – 3.12 | Full feature set; GUI uses `tkinter` which is bundled with the interpreter. |
| **Windows 11** | 21H2 | 3.10 – 3.12 | Same as Windows 10; no known issues. |
| **macOS** | 12.0 (Monterey) | 3.10 – 3.12 | GUI requires the native Aqua backend; command‑line works on all versions. |
| **Ubuntu Linux** | 20.04 LTS | 3.10 – 3.12 | Requires `tkinter` package (`sudo apt install python3-tk`). |
| **Arch Linux** | Rolling release | 3.10 – 3.12 | No additional steps beyond the standard Python installation. |

The toolkit interacts exclusively with the **save‑file format** used by the official PC release of *NieR Replicant ver.1.22474487139…*. It is **not** compatible with console save files, cloud‑based saves, or modified game binaries that alter the underlying data structures.

If you encounter a discrepancy between the version listed above and your local setup, please open an issue and provide the following information:

- Operating system and version
- Python interpreter version (`python --version`)
- Exact error message or stack trace

---
