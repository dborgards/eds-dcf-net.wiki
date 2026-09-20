# Migration Guide

This page helps you migrate from legacy `CanOpenFile` facade methods to the canonical format entry points introduced in v1.8.0 and finalized in **v1.9.0**.

---

## Upgrading to Newer Versions

No code changes are required when upgrading from v1.9.x → v1.13.0 — all additions are additive. Highlights you can adopt:

| Version | What was added |
|---------|----------------|
| **v1.11.0** | Typed OD value access (`GetParameterValue<T>`, `GetParameterValueAsObject`, typed `SetParameterValue`) with optional `$NODEID` evaluation |
| **v1.12.0** | Opt-in `CanOpenFileOptions.StrictParsing`; CompactSubObj expansion into individual sub-objects; `SubNumber` emission/validation; decimal `FileVersion` parsing (`010` → `10`); XDC commissioning omission semantics |
| **v1.13.0** | `Read*WithDiagnostics` parse-diagnostics channel; `CanOpenDataType` / `CanOpenObjectType` metadata constants; strong-named assembly; `EdsParseException.Code` |

> **Strong naming (v1.13.0):** if you consume EdsDcfNet on **.NET Framework** and upgrade to 1.13.0 or later, **rebuild** your project against the new package — the assembly identity changed from unsigned to strong-named. No source changes are required. On .NET (Core) 5+ nothing changes.

See the [CHANGELOG](https://github.com/dborgards/eds-dcf-net/blob/main/CHANGELOG.md) for the full release notes.

---

## Why Migrate?

Starting with v1.9.0, the recommended API uses format-specific entry points on `CanOpenFile`:

| Format | Entry point |
|--------|-------------|
| EDS | `CanOpenFile.Eds` |
| DCF | `CanOpenFile.Dcf` |
| CPJ | `CanOpenFile.Cpj` |
| XDD | `CanOpenFile.Xdd` |
| XDC | `CanOpenFile.Xdc` |

These entry points provide:

- **`CanOpenFileOptions`** — configurable input size limits in one place
- **`CanOpenWriteOptions`** — optional pre-write model validation
- **Stream and async overloads** — without adding more facade methods
- **Consistent naming** — `ReadFile`, `WriteFile`, `ReadString`, `WriteToString`, etc.

Legacy `Read*` / `Write*` / `EdsToDcf` facade methods remain for backward compatibility and delegate to the same implementation. Overloads that only supply default parameters are marked `[Obsolete]` (advisory) and will be removed in a future major release.

---

## Facade → Format Entry Point

Each format uses the same method names on its entry point. Replace the legacy facade prefix with the matching entry point:

| Legacy facade method | Canonical replacement |
|----------------------|------------------------|
| `ReadEds(...)`, `ReadDcf(...)`, … | `Eds.ReadFile(...)`, `Dcf.ReadFile(...)`, … |
| `ReadEdsFromString(...)`, … | `Eds.ReadString(...)`, `Dcf.ReadString(...)`, … |
| `ReadEds(stream, ...)`, … | `Eds.ReadStream(stream, ...)`, `Dcf.ReadStream(stream, ...)`, … |
| `ReadEdsAsync(path, ...)`, … | `Eds.ReadFileAsync(path, ...)`, `Dcf.ReadFileAsync(path, ...)`, … |
| `WriteEds(...)`, … | `Eds.WriteFile(...)`, `Dcf.WriteFile(...)`, … |
| `WriteEds(model, stream)`, … | `Eds.WriteStream(model, stream)`, … |
| `WriteEdsAsync(...)`, … | `Eds.WriteFileAsync(...)`, `Eds.WriteStreamAsync(...)`, … |
| `WriteEdsToString(...)`, … | `Eds.WriteToString(...)`, `Dcf.WriteToString(...)`, … |
| `EdsToDcf(...)` | `Eds.ConvertToDcf(...)` |

`CanOpenFile.Validate(...)` and `CanOpenFile.EnsureValid(...)` are unchanged.

---

## Example Migration

```csharp
// Before (legacy facade)
var eds = CanOpenFile.ReadEds("device.eds");
var dcf = CanOpenFile.EdsToDcf(eds, nodeId: 2, baudrate: 500);
CanOpenFile.WriteDcf(dcf, "device_node2.dcf");

// After (canonical entry points)
var eds = CanOpenFile.Eds.ReadFile("device.eds");
var dcf = CanOpenFile.Eds.ConvertToDcf(eds, nodeId: 2, baudrate: 500);
CanOpenFile.Dcf.WriteFile(dcf, "device_node2.dcf");
```

---

## Input Size Limits

Pass `CanOpenFileOptions` instead of a bare `maxInputSize` parameter:

```csharp
// Before
var xdd = CanOpenFile.ReadXdd("device.xdd", maxInputSize: 50L * 1024 * 1024);

// After
var xdd = CanOpenFile.Xdd.ReadFile(
    "device.xdd",
    new CanOpenFileOptions { MaxInputSize = 50L * 1024 * 1024 });
```

---

## Pre-Write Validation

Use `CanOpenWriteOptions.Validated` on format entry point write methods:

```csharp
// Before — no built-in write-time validation on facade methods
CanOpenFile.WriteDcf(dcf, "updated.dcf");

// After — validate automatically before writing
CanOpenFile.Dcf.WriteFile(dcf, "updated.dcf", CanOpenWriteOptions.Validated);
```

Or validate explicitly without writing:

```csharp
var issues = CanOpenFile.Validate(dcf);
if (issues.Count == 0)
    CanOpenFile.Dcf.WriteFile(dcf, "updated.dcf");
```

---

## EDS-to-DCF Conversion

```csharp
// Before
var dcf = CanOpenFile.EdsToDcf(eds, nodeId: 2, baudrate: 500);

// After
var dcf = CanOpenFile.Eds.ConvertToDcf(eds, nodeId: 2, baudrate: 500);
```

For deterministic generated timestamps (recommended in tests and reproducible builds), pass an explicit `DateTime`:

```csharp
var dcf = CanOpenFile.Eds.ConvertToDcf(
    eds, nodeId: 2, timestamp: DateTime.UtcNow, baudrate: 500);
```

---

## Stream and Async I/O

These capabilities are available only on format entry points:

```csharp
// Stream-based read
using var stream = File.OpenRead("device.eds");
var eds = CanOpenFile.Eds.ReadStream(stream);

// Async file I/O
using var cts = new CancellationTokenSource();
var eds = await CanOpenFile.Eds.ReadFileAsync("device.eds", cancellationToken: cts.Token);
await CanOpenFile.Eds.WriteFileAsync(eds, "device_updated.eds", cancellationToken: cts.Token);
```

Stream overloads do **not** dispose input or output streams — the caller owns stream lifetime.

---

## See Also

- [[Getting Started|Getting-Started]]
- [[API Reference|API-Reference]]
- [[Error Handling|Error-Handling#model-validation]]
- [CHANGELOG v1.9.0](https://github.com/dborgards/eds-dcf-net/releases/tag/v1.9.0)
