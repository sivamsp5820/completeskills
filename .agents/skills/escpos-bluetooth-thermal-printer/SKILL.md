---
name: escpos-bluetooth-thermal-printer
description: Comprehensive expert guide for building POS billing applications with 2-inch (58mm) and 3-inch (80mm) thermal bill formatting and Bluetooth print sending (ESC/POS, Bluetooth Classic SPP, BLE, chunking, and mobile integration).
---

# ESC/POS Bluetooth Thermal Printing Expert

This skill provides complete technical patterns, command sets, receipt formatting specifications, and Bluetooth communication architecture for building mobile POS billing applications with 2-inch (58mm) and 3-inch (80mm) thermal printers.

---

## 1. Thermal Paper Specifications: 2-Inch vs 3-Inch

Thermal POS printers operate on fixed dot densities (typically 203 DPI / 8 dots per mm). Receipts must be formatted based on exact character column budgets:

| Metric | 2-Inch (58mm Paper) | 3-Inch (80mm Paper) |
| :--- | :--- | :--- |
| **Physical Paper Width** | 58 mm (±0.5 mm) | 80 mm (±0.5 mm) |
| **Effective Print Width** | 48 mm (384 dots) | 72 mm (576 dots) |
| **Font A (12×24 dots)** | **32 characters/line** | **48 characters/line** (some 42) |
| **Font B (9×17 dots)** | **42 characters/line** | **64 characters/line** |
| **Line Divider String** | `--------------------------------` (32 chars) | `------------------------------------------------` (48 chars) |
| **Common Use Cases** | Mobile billing, food trucks, parking, bus ticketing | Supermarket, fine dining, department store, GST tax invoices |

---

## 2. Receipt Column Layout Architecture

### 2-Inch (32 Columns) Layout Grid
Total width = 32 columns. Keep column headers compact:
```text
Item               Qty  Price  Total
--------------------------------
Masala Dosa          2  60.00 120.00
Filter Coffee        1  30.00  30.00
--------------------------------
Subtotal:                     150.00
Tax (5% GST):                   7.50
--------------------------------
GRAND TOTAL:                 157.50
```
- **Item Name**: 16 characters (wrap overflowing text to next line)
- **Qty**: 4 characters (right-aligned)
- **Price**: 5 characters (right-aligned)
- **Total**: 7 characters (right-aligned)
- *Total: 16 + 4 + 5 + 7 = 32 columns*

### 3-Inch (48 Columns) Layout Grid
Total width = 48 columns. Allows rich descriptions, HSN/SKU, and tax rates:
```text
Item Description           Qty    Rate   Disc%     Total
------------------------------------------------
Paneer Butter Masala         2  240.00    5.0%    456.00
Butter Naan                  4   45.00    0.0%    180.00
Jeera Rice                   1  160.00    0.0%    160.00
------------------------------------------------
Subtotal:                                         796.00
CGST @ 2.5%:                                       19.90
SGST @ 2.5%:                                       19.90
Round Off:                                         +0.20
------------------------------------------------
GRAND TOTAL (INR):                                836.00
```
- **Item Description**: 24 characters
- **Qty**: 4 characters
- **Rate**: 7 characters
- **Disc / Tax**: 6 characters
- **Total**: 7 characters
- *Total: 24 + 4 + 7 + 6 + 7 = 48 columns*

---

## 3. Raw ESC/POS Command Byte Sequences

Standard ESC/POS commands required for thermal bill generation:

### Printer Control
- **Initialize Printer**: `[0x1B, 0x40]` (`ESC @`) - Clears print buffer, resets formatting to defaults.
- **Line Feed**: `[0x0A]` (`LF`)
- **Feed n Lines**: `[0x1B, 0x64, n]` (`ESC d n`)
- **Paper Cut (Full)**: `[0x1D, 0x56, 0x00]` (`GS V 0`)
- **Paper Cut (Partial)**: `[0x1D, 0x56, 0x01]` (`GS V 1`)
- **Feed n Lines & Partial Cut**: `[0x1D, 0x56, 0x42, n]` (`GS V 'B' n`)
- **Cash Drawer Pulse**: `[0x1B, 0x70, 0x00, 0x19, 0xFA]` (`ESC p 0 25 250`)

### Text Alignment
- **Left Align**: `[0x1B, 0x61, 0x00]` (`ESC a 0`)
- **Center Align**: `[0x1B, 0x61, 0x01]` (`ESC a 1`)
- **Right Align**: `[0x1B, 0x61, 0x02]` (`ESC a 2`)

### Text Styling & Sizing
- **Bold ON**: `[0x1B, 0x45, 0x01]` (`ESC E 1`)
- **Bold OFF**: `[0x1B, 0x45, 0x00]` (`ESC E 0`)
- **Underline (1 dot)**: `[0x1B, 0x2D, 0x01]` (`ESC - 1`)
- **Underline OFF**: `[0x1B, 0x2D, 0x00]` (`ESC - 0`)
- **Character Font A (12×24)**: `[0x1B, 0x4D, 0x00]` (`ESC M 0`)
- **Character Font B (9×17)**: `[0x1B, 0x4D, 0x01]` (`ESC M 1`)
- **Character Size**: `[0x1D, 0x21, n]` (`GS ! n`)
  - Normal: `0x00`
  - Double-Height: `0x01`
  - Double-Width: `0x10`
  - Double-Height & Double-Width: `0x11`
- **Inverted Print (White on Black)**:
  - ON: `[0x1D, 0x42, 0x01]` (`GS B 1`)
  - OFF: `[0x1D, 0x42, 0x00]` (`GS B 0`)

### Barcode & QR Code
- **QR Code (Model 2)**:
  - Set size: `[0x1D, 0x28, 0x6B, 0x03, 0x00, 0x31, 0x43, module_size]`
  - Set error correction: `[0x1D, 0x28, 0x6B, 0x03, 0x00, 0x31, 0x45, error_level]`
  - Store data: `[0x1D, 0x28, 0x6B, len_low, len_high, 0x31, 0x50, 0x30, ...data]`
  - Print QR: `[0x1D, 0x28, 0x6B, 0x03, 0x00, 0x31, 0x51, 0x30]`

---

## 4. Bluetooth Protocol & Transmission Architecture

### Bluetooth Classic (SPP) vs BLE (Bluetooth Low Energy)
1. **Bluetooth Classic SPP (Serial Port Profile)**:
   - **Recommended** for thermal receipt printers.
   - Standard SPP UUID: `00001101-0000-1000-8000-00805F9B34FB`.
   - Establishes a raw RFCOMM continuous stream socket.
   - High throughput, reliable delivery.
2. **Bluetooth Low Energy (BLE GATT)**:
   - Used by specific portable battery printers.
   - Subject to MTU limitations (default 20-23 bytes, negotiable up to 512 bytes).
   - Requires custom write characteristic handling (Write Without Response / `writeType: withoutResponse`).

### Critical Buffer Overflow Mitigation: Packet Chunking
> [!WARNING]
> Low-cost thermal printers have tiny onboard microcontroller buffers (often 512 bytes to 2 KB). Sending a raw 8 KB receipt or bitmap image in a single stream payload will cause buffer overflows, leading to skipped lines, printer lockups, or random garbage characters.

**Chunking Algorithm**:
1. Break byte array into chunks of **100 - 200 bytes**.
2. Write chunk to the Bluetooth socket / stream.
3. Pause for **20 ms - 50 ms** between chunks.
4. Conclude with line feeds (`0x0A, 0x0A, 0x0A`) and optional cut (`0x1D, 0x56, 0x00`).

---

## 5. Mobile Permissions Setup

### Android Permissions (`AndroidManifest.xml`)
For Android 12+ (API 31+):
```xml
<!-- Android 12+ Bluetooth permissions -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
                 android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

<!-- Legacy Bluetooth permissions for Android 11 and below -->
<uses-permission android:name="android.permission.BLUETOOTH"
                 android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN"
                 android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"
                 android:maxSdkVersion="30" />
```

### iOS Configuration (`Info.plist`)
```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>This app requires Bluetooth access to connect to thermal POS receipt printers.</string>
<key>NSBluetoothPeripheralUsageDescription</key>
<string>This app requires Bluetooth access to connect to thermal POS receipt printers.</string>
```

---

## 6. Implementation Patterns in Flutter

Recommended libraries:
- `print_bluetooth_thermal`: High-performance Bluetooth Classic and BLE printing for Android/iOS.
- `esc_pos_utils_plus`: Generator for standard ESC/POS byte streams with paper dimension support (`PaperSize.mm58`, `PaperSize.mm80`).

### Code Snippet: Generating 2" & 3" Receipts
```dart
import 'package:esc_pos_utils_plus/esc_pos_utils_plus.dart';
import 'package:print_bluetooth_thermal/print_bluetooth_thermal.dart';

enum PosPaperSize { inch2, inch3 }

class PosPrinterService {
  Future<List<int>> generateBillBytes({
    required PosPaperSize paperSize,
    required String storeName,
    required String invoiceNo,
    required List<Map<String, dynamic>> items,
    required double subtotal,
    required double tax,
    required double grandTotal,
  }) async {
    final profile = await CapabilityProfile.load();
    final generator = Generator(
      paperSize == PosPaperSize.inch2 ? PaperSize.mm58 : PaperSize.mm80,
      profile,
    );

    List<int> bytes = [];
    bytes += generator.reset();

    // 1. Header
    bytes += generator.text(
      storeName,
      styles: const PosStyles(
        align: PosAlign.center,
        height: PosTextSize.size2,
        width: PosTextSize.size2,
        bold: true,
      ),
    );
    bytes += generator.text('Invoice #: $invoiceNo',
        styles: const PosStyles(align: PosAlign.center));
    bytes += generator.hr();

    // 2. Table Column Allocations
    if (paperSize == PosPaperSize.inch2) {
      // 2-inch (32 cols total): 16 + 4 + 5 + 7
      bytes += generator.row([
        PosColumn(text: 'Item', width: 6),
        PosColumn(text: 'Qty', width: 2, styles: const PosStyles(align: PosAlign.right)),
        PosColumn(text: 'Price', width: 2, styles: const PosStyles(align: PosAlign.right)),
        PosColumn(text: 'Tot', width: 2, styles: const PosStyles(align: PosAlign.right)),
      ]);
    } else {
      // 3-inch (48 cols total): 24 + 4 + 8 + 12
      bytes += generator.row([
        PosColumn(text: 'Description', width: 6),
        PosColumn(text: 'Qty', width: 2, styles: const PosStyles(align: PosAlign.right)),
        PosColumn(text: 'Rate', width: 2, styles: const PosStyles(align: PosAlign.right)),
        PosColumn(text: 'Total', width: 2, styles: const PosStyles(align: PosAlign.right)),
      ]);
    }
    bytes += generator.hr();

    // 3. Items
    for (var item in items) {
      bytes += generator.row([
        PosColumn(text: item['name'].toString(), width: 6),
        PosColumn(text: item['qty'].toString(), width: 2, styles: const PosStyles(align: PosAlign.right)),
        PosColumn(text: item['price'].toStringAsFixed(2), width: 2, styles: const PosStyles(align: PosAlign.right)),
        PosColumn(text: item['total'].toStringAsFixed(2), width: 2, styles: const PosStyles(align: PosAlign.right)),
      ]);
    }
    bytes += generator.hr();

    // 4. Totals
    bytes += generator.text('Subtotal: ${subtotal.toStringAsFixed(2)}',
        styles: const PosStyles(align: PosAlign.right));
    bytes += generator.text('Tax: ${tax.toStringAsFixed(2)}',
        styles: const PosStyles(align: PosAlign.right));
    bytes += generator.text(
      'TOTAL: ${grandTotal.toStringAsFixed(2)}',
      styles: const PosStyles(
        align: PosAlign.right,
        bold: true,
        height: PosTextSize.size1,
        width: PosTextSize.size1,
      ),
    );

    // 5. Footer & Cut
    bytes += generator.feed(2);
    bytes += generator.text('Thank you for your visit!',
        styles: const PosStyles(align: PosAlign.center));
    bytes += generator.feed(3);
    bytes += generator.cut();

    return bytes;
  }

  /// Sends bytes to printer in throttled chunks to prevent buffer overflow
  Future<bool> sendBytesChunked(String macAddress, List<int> bytes) async {
    final connected = await PrintBluetoothThermal.connect(macPrinterAddress: macAddress);
    if (!connected) return false;

    const chunkSize = 150;
    for (int i = 0; i < bytes.length; i += chunkSize) {
      final end = (i + chunkSize < bytes.length) ? i + chunkSize : bytes.length;
      final chunk = bytes.sublist(i, end);
      await PrintBluetoothThermal.writeBytes(chunk);
      await Future.delayed(const Duration(milliseconds: 25));
    }
    return true;
  }
}
```
