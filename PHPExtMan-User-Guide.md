**PHPExtMan** is a fast, modern desktop application and command-line utility for managing PHP extensions across Windows, macOS, and Linux.

---

## Graphical Desktop App Guide

### 1. Launching the App

When you open PHPExtMan, the application automatically scans your system environment using a smart 4-tier discovery pipeline. It auto-detects system `PATH` binaries, co-located `php.ini` files, and local server stacks (such as XAMPP, Laragon, WampServer, Chocolatey, Scoop, and Laravel Herd).

### 2. Environment Configuration Header

The top header card displays:

- **PHP Executable:** The active PHP binary path.
- **Loaded php.ini File:** The active configuration file path.
- **Browse Buttons:** Click **Browse** next to either field to manually select custom binary or `php.ini` locations.
- **Rescan Environment:** Click the circular refresh icon to trigger a fresh scan of the environment.

### 3. Extension Inspection & Toggling

- **Extension Name:** Shows the clear description (e.g. `cURL`, `OpenSSL`, `PDO MySQL`), with special badges for `Zend` or `Built-in` virtual extensions.
- **Filename:** Monospace display of the physical extension file (e.g. `php_curl.dll`).
- **Version:** Displays the extracted DLL version string (e.g. `8.3.6.0`).
- **Status Toggle Switch:** Flip the Material 3 switch to immediately enable or disable an extension. The app safely updates `php.ini` in the background and displays a confirmation toast.

### 4. Real-Time Search & Filters

- **Search Bar:** Type any keyword to instantly filter extensions by name, file name, or description.
- **Status Filter:** Click **All**, **Enabled Only**, or **Disabled Only** to narrow down the displayed extensions list.

### 5. Exporting to CSV

- Click the **Export** button in the top bar to display the export popup menu.
- Choose between:
  - **All Extensions**
  - **Only Enabled Extensions**
  - **Only Disabled Extensions**
- Select your save location. Once exported, a green notification popup will appear at the bottom featuring two convenient action buttons:
  - **Open Folder:** Highlights the exported CSV file directly in Windows File Explorer.
  - **Open File:** Opens the exported CSV file in Microsoft Excel or your default CSV viewer.