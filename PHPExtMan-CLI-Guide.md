Command Line (CLI) Guide

PHPExtMan includes a native standalone executable (`phpextman.exe`) for automated scripting and terminal management.

### CLI Syntax

```powershell
phpextman <extension_name> --task=enable|disable|status
phpextman --task=export-all|export-enabled|export-disabled -o <output_csv_file>
```

### CLI Command Reference

| Command / Flag | Description | Example |
| --- | --- | --- |
| `<name> --task=enable` | Enables the specified extension in `php.ini`. | `phpextman curl --task=enable` |
| `<name> --task=disable` | Disables the specified extension in `php.ini`. | `phpextman openssl --task=disable` |
| `<name> --task=status` | Prints whether an extension is `Enabled`, `Disabled`, or `Not Found`. | `phpextman mbstring --task=status` |
| `--task=export-all -o <file>` | Exports all discovered extensions to CSV. | `phpextman --task=export-all -o report.csv` |
| `--task=export-enabled -o <file>` | Exports only active/enabled extensions to CSV. | `phpextman --task=export-enabled -o enabled.csv` |
| `--task=export-disabled -o <file>` | Exports only inactive/disabled extensions to CSV. | `phpextman --task=export-disabled -o disabled.csv` |