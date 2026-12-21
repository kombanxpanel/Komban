# NovaOS

A lightweight, safety-first Windows utility with a modern dark interface.

NovaOS provides a live system overview, a read-only startup-app viewer, a conservative temporary-file cleaner, and a practical system-health checklist.

## Features

- **Live dashboard:** CPU, memory, and system-drive usage.
- **Startup viewer:** lists Run-key startup entries; it does not edit the registry.
- **Temporary-file cleaner:** scans only the current user's temporary directory, skips files modified within the last hour, does not follow directory symlinks, and leaves locked files alone.
- **System checks:** practical links and recommendations for Windows maintenance.
- **Safety-first:** no hidden registry tweaks, debloating, service disabling, or automatic changes to Windows settings.

## Requirements

- Windows 10 or Windows 11
- Python 3.10 or newer
- Internet access for the initial dependency installation

## Run from source

1. Install Python from [python.org](https://www.python.org/downloads/). During setup, enable **Add Python to PATH**.
2. Download or clone this repository.
3. Open PowerShell in the project folder.
4. Create and activate a virtual environment:

   ```powershell
   py -3 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

5. Install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

6. Launch NovaOS:

   ```powershell
   python main.py
   ```

If PowerShell blocks activation, run the app directly with:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

## Safety notes

- The startup page is **read-only**. Use Windows Settings to change startup behavior.
- Cleanup permanently deletes eligible files from the user temporary folder. Scan first and review the estimate. Do not run cleanup while installing software or troubleshooting an application.
- Temporary files can be in use; those files are skipped. NovaOS does not guarantee that every file is safe to remove.
- NovaOS does not require administrator privileges for normal use.
- System metrics are estimates reported by the operating system and may fluctuate.

## Project structure

```text
NovaOS/
├── main.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
└── novaos/
    ├── __init__.py
    ├── app.py
    ├── cleanup.py
    ├── startup.py
    └── system_info.py
```

## Contributing

Issues and pull requests are welcome. Please include reproduction steps for bugs and describe any system changes clearly. Features that modify Windows settings should be opt-in, transparent, and reversible.

## License

MIT. See [LICENSE](LICENSE).
