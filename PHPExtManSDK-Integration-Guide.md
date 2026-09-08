`PHPExtManSDK` (`php_ext_man_sdk`) is a headless Dart package that allows you to discover, inspect, extract DLL version metadata, mutate `php.ini` files, and export PHP extension configurations across Windows, macOS, and Linux.

---

## 1. Package Installation

Add `php_ext_man_sdk` as a dependency in your `pubspec.yaml`:

```yaml
dependencies:
  php_ext_man_sdk:
    path: ../sdk # Or relative/git path
```

Then run:

```bash
dart pub get
```

---

## 2. API Reference

### A. Data Models

#### `PhpConfig`

```dart
class PhpConfig {
  final String? phpBinaryPath;
  final String? phpIniPath;
  final String? extensionDir;
  final String resolutionTier;
  final bool isValid;
  final String? errorMessage;
}
```

#### `PhpExtension`

```dart
class PhpExtension {
  final String name;            // Normalized name (e.g. "curl")
  final String fileDescription; // Extracted DLL description or fallback
  final String fileName;        // Physical filename (e.g. "php_curl.dll")
  final String fileVersion;     // Extracted DLL version (e.g. "8.3.6.0")
  final bool isEnabled;         // Active status in php.ini
  final bool isZend;            // True if zend_extension
  final bool isBuiltIn;         // True if virtual/built-in INI extension
  final String? fullPath;       // Absolute binary file path
}
```

---

### B. Core Services

#### 1. `PhpDiscoveryService`

Discovers PHP binaries and active `php.ini` via a 4-tier pipeline.

```dart
// Auto-discovery across system PATH and known server stacks
PhpConfig config = await PhpDiscoveryService.discover();

// Manual override for custom PHP paths
PhpConfig customConfig = await PhpDiscoveryService.discover(
  overrideBinaryPath: 'C:\\my_php\\php.exe',
  overrideIniPath: 'C:\\my_php\\php.ini',
);
```

#### 2. `ExtensionScanner`

Scans the extension directory and parses `php.ini` directives.

```dart
List<PhpExtension> extensions = await ExtensionScanner.scan(config);
for (var ext in extensions) {
  print('${ext.name}: ${ext.isEnabled ? "Enabled" : "Disabled"} (${ext.fileVersion})');
}
```

#### 3. `PhpIniMutator`

Atomically enables or disables extensions in `php.ini`.

```dart
// Enable curl extension
bool success = await PhpIniMutator.setExtensionStatus(
  iniPath: config.phpIniPath!,
  extensionName: 'curl',
  enable: true,
);

// Disable openssl extension
bool success = await PhpIniMutator.setExtensionStatus(
  iniPath: config.phpIniPath!,
  extensionName: 'openssl',
  enable: false,
);
```

#### 4. `CsvExporter`

Generates RFC-4180 compliant CSV content from extension lists.

```dart
String csv = CsvExporter.toCsv(extensions);
File('report.csv').writeAsStringSync(csv);
```

---

## 3. Step-by-Step Integration Examples

### Example 1: Pure Dart CLI Tool

```dart
import 'dart:io';
import 'package:php_ext_man_sdk/php_extension_manager.dart';

void main() async {
  // 1. Discover Environment
  final config = await PhpDiscoveryService.discover();
  print('Discovered PHP via: ${config.resolutionTier}');
  print('Loaded INI: ${config.phpIniPath}');

  if (!config.isValid) {
    print('Failed to resolve PHP configuration.');
    return;
  }

  // 2. Scan Extensions
  final list = await ExtensionScanner.scan(config);
  print('Total Extensions Discovered: ${list.length}');

  // 3. Toggle Status
  final curl = list.firstWhere((e) => e.name == 'curl');
  print('toggling ${curl.name} status...');
  await PhpIniMutator.setExtensionStatus(
    iniPath: config.phpIniPath!,
    extensionName: curl.name,
    enable: !curl.isEnabled,
  );

  // 4. Export CSV
  final csvContent = CsvExporter.toCsv(list);
  File('php_report.csv').writeAsStringSync(csvContent);
  print('Exported report to php_report.csv');
}
```

### Example 2: Flutter Riverpod State Management Integration

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:php_ext_man_sdk/php_extension_manager.dart';

final phpConfigProvider = FutureProvider<PhpConfig>((ref) async {
  return await PhpDiscoveryService.discover();
});

final extensionListProvider = FutureProvider.family<List<PhpExtension>, PhpConfig>((ref, config) async {
  return await ExtensionScanner.scan(config);
});
```