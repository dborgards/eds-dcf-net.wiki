# API Reference

The public API surface of EdsDcfNet (v1.13.0). All file operations are available through format-specific entry points on the static `CanOpenFile` class, plus typed and string extension methods on `ObjectDictionary`.

---

## `CanOpenFile` — Main Entry Point

`CanOpenFile` is a **static class** with no state. For new code, use the format entry points below instead of the legacy `Read*` / `Write*` / `EdsToDcf` facade methods (those remain for backward compatibility but are marked `[Obsolete]` when they only supply default parameters).

```csharp
using EdsDcfNet;
```

| Entry point | Model type | Example |
|-------------|------------|---------|
| `CanOpenFile.Eds` | `ElectronicDataSheet` | `CanOpenFile.Eds.ReadFile("device.eds")` |
| `CanOpenFile.Dcf` | `DeviceConfigurationFile` | `CanOpenFile.Dcf.WriteFile(dcf, "out.dcf")` |
| `CanOpenFile.Cpj` | `NodelistProject` | `CanOpenFile.Cpj.ReadFile("network.cpj")` |
| `CanOpenFile.Xdd` | `ElectronicDataSheet` | `CanOpenFile.Xdd.ReadFile("device.xdd")` |
| `CanOpenFile.Xdc` | `DeviceConfigurationFile` | `CanOpenFile.Xdc.ReadFile("device.xdc")` |

---

## Format Entry Point Methods

Each format entry point (`Eds`, `Dcf`, `Cpj`, `Xdd`, `Xdc`) exposes the same read/write surface. Replace `Eds` with the appropriate entry point for other formats.

### Read Methods

```csharp
TModel ReadFile(string filePath, CanOpenFileOptions? options = null)
Task<TModel> ReadFileAsync(string filePath, CanOpenFileOptions? options = null, CancellationToken cancellationToken = default)
TModel ReadString(string content, CanOpenFileOptions? options = null)
TModel ReadStream(Stream stream, CanOpenFileOptions? options = null)
Task<TModel> ReadStreamAsync(Stream stream, CanOpenFileOptions? options = null, CancellationToken cancellationToken = default)
```

| Method | Description |
|--------|-------------|
| `ReadFile` | Reads and parses a file from disk |
| `ReadFileAsync` | Asynchronous file read |
| `ReadString` | Parses from a string (useful for unit tests or in-memory processing) |
| `ReadStream` | Parses from a stream; **does not dispose** the stream |
| `ReadStreamAsync` | Asynchronous stream read; **does not dispose** the stream |

**Throws:** `EdsParseException` on parse errors, `IOException` on file access errors

### Read Methods with Parse Diagnostics (v1.13.0)

```csharp
CanOpenReadResult<TModel> ReadFileWithDiagnostics(string filePath, CanOpenFileOptions? options = null)
Task<CanOpenReadResult<TModel>> ReadFileWithDiagnosticsAsync(string filePath, CanOpenFileOptions? options = null, CancellationToken cancellationToken = default)
CanOpenReadResult<TModel> ReadStringWithDiagnostics(string content, CanOpenFileOptions? options = null)
CanOpenReadResult<TModel> ReadStreamWithDiagnostics(Stream stream, CanOpenFileOptions? options = null)
Task<CanOpenReadResult<TModel>> ReadStreamWithDiagnosticsAsync(Stream stream, CanOpenFileOptions? options = null, CancellationToken cancellationToken = default)
```

Same lenient parsing as the plain read methods, but every silent repair is reported as a `ParseDiagnostic` alongside the model. See [[Error Handling|Error-Handling#parse-diagnostics-v1130]].

**Input size limit:** All read methods apply a default limit of **10 MB** (`CanOpenFileOptions.Default`). Override with `CanOpenFileOptions`:

```csharp
var xdd = CanOpenFile.Xdd.ReadFile(
    "large-device.xdd",
    new CanOpenFileOptions { MaxInputSize = 50L * 1024 * 1024 });
```

---

### Write Methods

```csharp
void WriteFile(TModel model, string filePath)
void WriteFile(TModel model, string filePath, CanOpenWriteOptions? options)
void WriteStream(TModel model, Stream stream)
void WriteStream(TModel model, Stream stream, CanOpenWriteOptions? options)
Task WriteFileAsync(TModel model, string filePath, CancellationToken cancellationToken = default)
Task WriteFileAsync(TModel model, string filePath, CanOpenWriteOptions? options, CancellationToken cancellationToken = default)
Task WriteStreamAsync(TModel model, Stream stream, CancellationToken cancellationToken = default)
Task WriteStreamAsync(TModel model, Stream stream, CanOpenWriteOptions? options, CancellationToken cancellationToken = default)
string WriteToString(TModel model)
```

| Method | Description |
|--------|-------------|
| `WriteFile` / `WriteStream` | Serializes to file or stream (UTF-8 without BOM) |
| `WriteFileAsync` / `WriteStreamAsync` | Asynchronous write |
| `WriteToString` | Serializes to a .NET string |

**Throws:** Format-specific write exceptions (`EdsWriteException`, `DcfWriteException`, etc.), `ModelValidationException` when `CanOpenWriteOptions.Validated` is used and the model is invalid, `IOException` on file access errors

**Pre-write validation:**

```csharp
CanOpenFile.Dcf.WriteFile(dcf, "updated.dcf", CanOpenWriteOptions.Validated);
```

Stream write overloads do **not** dispose output streams — the caller owns stream lifetime.

---

## EDS-to-DCF Conversion

Conversion lives on the EDS entry point:

```csharp
DeviceConfigurationFile ConvertToDcf(
    ElectronicDataSheet eds,
    byte nodeId,
    ushort baudrate = 250,
    string? nodeName = null)

DeviceConfigurationFile ConvertToDcf(
    ElectronicDataSheet eds,
    byte nodeId,
    DateTime timestamp,
    ushort baudrate = 250,
    string? nodeName = null)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `eds` | `ElectronicDataSheet` | — | Source EDS (not modified) |
| `nodeId` | `byte` | — | Node address, **must be 1–127** |
| `timestamp` | `DateTime` | `DateTime.UtcNow` | Used for generated DCF file metadata |
| `baudrate` | `ushort` | `250` | Baud rate in kbit/s |
| `nodeName` | `string?` | `null` | Human-readable node name |

**Returns:** A fully independent `DeviceConfigurationFile` (deep copy of EDS)

**Notes:**
- `FileRevision` in the generated DCF is incremented from the source EDS, clamped at **255**
- Pass an explicit `timestamp` (typically `DateTime.UtcNow`) for deterministic output in tests
- **Throws:** `ArgumentException` if `nodeId` is outside 1–127, `EdsParseException` on `$NODEID` formula errors

---

## Model Validation

```csharp
IReadOnlyList<ValidationIssue> Validate(ElectronicDataSheet eds)
IReadOnlyList<ValidationIssue> Validate(DeviceConfigurationFile dcf)
IReadOnlyList<ValidationIssue> Validate(NodelistProject cpj)

Task<IReadOnlyList<ValidationIssue>> ValidateAsync(ElectronicDataSheet eds, CancellationToken cancellationToken = default)
Task<IReadOnlyList<ValidationIssue>> ValidateAsync(DeviceConfigurationFile dcf, CancellationToken cancellationToken = default)
Task<IReadOnlyList<ValidationIssue>> ValidateAsync(NodelistProject cpj, CancellationToken cancellationToken = default)

void EnsureValid(ElectronicDataSheet eds)
void EnsureValid(DeviceConfigurationFile dcf)
void EnsureValid(NodelistProject cpj)

Task EnsureValidAsync(ElectronicDataSheet eds, CancellationToken cancellationToken = default)
Task EnsureValidAsync(DeviceConfigurationFile dcf, CancellationToken cancellationToken = default)
Task EnsureValidAsync(NodelistProject cpj, CancellationToken cancellationToken = default)
```

`Validate` / `ValidateAsync` return path-based `ValidationIssue` entries (empty list when valid). `EnsureValid` / `EnsureValidAsync` throw `ModelValidationException` when issues are found. Async overloads support cooperative cancellation.

Current checks include:
- Commissioning constraints (Node-ID range `1..127` for commissioned nodes; `NodeId == 0` accepted only when commissioning is omitted)
- Device info constraints (name/order-code length, granularity limit)
- Object dictionary consistency (list membership, duplicates, missing entries)
- Object-level constraints (object type validity, parameter-name length, SubNumber mismatch)

```csharp
using EdsDcfNet.Validation;

var issues = CanOpenFile.Validate(dcf);
foreach (var issue in issues)
    Console.WriteLine(issue);
```

---

## Options Types

### `CanOpenFileOptions`

Shared read options for all format entry points. The type is immutable (`init`-only) and a single instance can be reused across threads.

| Property | Default | Description |
|----------|---------|-------------|
| `MaxInputSize` | 10 MiB | Maximum input size (file bytes or decoded character count) |
| `StrictParsing` | `false` | When `true`, silent lenient-mode coercions throw `EdsParseException` instead (v1.12.0). Coverage: duplicate INI keys, unknown boolean / present-flag / access-type tokens, XDD/XDC baud-rate strings, `FileVersion` / `FileRevision` tooling forms, missing XDD/XDC `index` / `objectType`, malformed DummyUsage keys and unsigned numeric attributes. |

```csharp
public static CanOpenFileOptions Default { get; }
```

```csharp
// Lenient read (default)
var eds = CanOpenFile.Eds.ReadFile("device.eds");

// Strict read — fail fast on malformed tokens
var edsStrict = CanOpenFile.Eds.ReadFile(
    "device.eds",
    new CanOpenFileOptions { StrictParsing = true });
```

### `CanOpenWriteOptions`

Optional write behavior for format entry point write methods.

| Property | Default | Description |
|----------|---------|-------------|
| `ValidateBeforeWrite` | `false` | When `true`, validates the model and throws `ModelValidationException` on failure |

```csharp
public static CanOpenWriteOptions Default { get; }      // validation disabled
public static CanOpenWriteOptions Validated { get; }    // validation enabled
```

---

## Parse Diagnostics Types (v1.13.0)

```csharp
using EdsDcfNet.Diagnostics;
```

| Type | Description |
|------|-------------|
| `CanOpenReadResult<TModel>` | Result of a `Read*WithDiagnostics` call: `Model`, `Diagnostics` (`IReadOnlyList<ParseDiagnostic>`), `HasDiagnostics` |
| `ParseDiagnostic` | One lenient-mode repair: `Severity`, `Code`, `Path`, `Message`, `Line`, `RawValue`, `CoercedTo` |
| `ParseSeverity` | `Info` / `Warning` / `Error` |
| `ParseDiagnosticCodes` | Stable string constants for every reported condition, e.g. `IniDuplicateKey` (`"INI_DUPLICATE_KEY"`), `UnknownBooleanToken`, `UnknownAccessTypeToken`, `XddMissingIndex`, `XddMissingObjectType`, `XddUnknownBaudRate`, `XddInvalidNumericAttribute` |

`ParseDiagnostic.ToString()` renders a single line, e.g. `[Warning] INI_DUPLICATE_KEY at FileInfo.FileName:42: …`. The same condition that reports a diagnostic in lenient mode throws an `EdsParseException` with the same `Code` under `StrictParsing`.

---

## Legacy Facade Methods

The following static methods on `CanOpenFile` remain for backward compatibility and delegate to the format entry points above. Overloads that only supply default parameters are marked `[Obsolete]` (advisory) and will be removed in a future major release.

| Legacy method | Canonical replacement |
|---------------|----------------------|
| `ReadEds(...)`, `ReadDcf(...)`, … | `Eds.ReadFile(...)`, `Dcf.ReadFile(...)`, … |
| `ReadEdsFromString(...)`, … | `Eds.ReadString(...)`, `Dcf.ReadString(...)`, … |
| `WriteEds(...)`, … | `Eds.WriteFile(...)`, `Dcf.WriteFile(...)`, … |
| `WriteEdsToString(...)`, … | `Eds.WriteToString(...)`, `Dcf.WriteToString(...)`, … |
| `EdsToDcf(...)` | `Eds.ConvertToDcf(...)` |

See [[Migration Guide|Migration-Guide]] for a complete mapping.

---

## Data Models

### `ElectronicDataSheet`

| Property | Type | Description |
|----------|------|-------------|
| `FileInfo` | `EdsFileInfo` | `[FileInfo]` section metadata |
| `DeviceInfo` | `DeviceInfo` | `[DeviceInfo]` section |
| `ObjectDictionary` | `ObjectDictionary` | All OD objects |
| `Comments` | `Comments?` | `[Comments]` section |
| `SupportedModules` | `List<ModuleInfo>` | Modular device modules |
| `DynamicChannels` | `DynamicChannels?` | CiA 302-4 dynamic channels |
| `Tools` | `List<ToolInfo>` | Tool sections |
| `AdditionalSections` | `Dictionary<string, Dictionary<string, string>>` | Unknown sections |
| `ApplicationProcess` | `ApplicationProcess?` | Typed CiA 311 §6.4.5 model; `null` for EDS files or when element is absent |

---

### `DeviceConfigurationFile`

All properties of `ElectronicDataSheet`, plus:

| Property | Type | Description |
|----------|------|-------------|
| `DeviceCommissioning` | `DeviceCommissioning` | `[DeviceCommissioning]` section |
| `ConnectedModules` | `List<int>` | Plugged-in module slots |

---

### `DeviceCommissioning`

| Property | Type | Description |
|----------|------|-------------|
| `NodeId` | `byte` | Node address (1–127) |
| `NodeName` | `string` | Human-readable name |
| `Baudrate` | `ushort` | Baud rate in kbit/s |
| `NetNumber` | `uint` | Network number |
| `NetworkName` | `string` | Network name |
| `CANopenManager` | `bool` | Is the node a CANopen manager? |
| `LssSerialNumber` | `uint?` | LSS serial number |
| `NodeRefd` | `string?` | Node reference (e.g., database ID) |
| `NetRefd` | `string?` | Network reference |

---

### `DeviceInfo`

| Property | Type | Description |
|----------|------|-------------|
| `VendorName` | `string` | Manufacturer name |
| `VendorNumber` | `uint` | Manufacturer ID (CiA assigned) |
| `ProductName` | `string` | Device name |
| `ProductNumber` | `uint` | Product code |
| `RevisionNumber` | `uint` | Firmware revision |
| `OrderCode` | `string` | Order/part number |
| `SupportedBaudRates` | `BaudRates` | Supported baud rates |
| `SimpleBootUpMaster` | `bool` | NMT master capability |
| `SimpleBootUpSlave` | `bool` | NMT slave capability |
| `NrOfRxPdo` | `ushort` | Number of RPDOs |
| `NrOfTxPdo` | `ushort` | Number of TPDOs |
| `LssSupported` | `bool` | LSS layer setting services |
| `CANopenSafetySupported` | `bool` | EN 50325-5 safety support |

---

### `CanOpenObject`

| Property | Type | Description |
|----------|------|-------------|
| `Index` | `ushort` | OD index (0x0000–0xFFFF) |
| `ParameterName` | `string` | Object name |
| `ObjectType` | `byte` | VAR=0x07, ARRAY=0x08, RECORD=0x09 |
| `DataType` | `ushort?` | CiA data type code |
| `AccessType` | `AccessType` | ro / wo / rw / rwr / rww / const |
| `DefaultValue` | `string?` | EDS default value |
| `ParameterValue` | `string?` | DCF configured value |
| `Denotation` | `string?` | Optional label (DCF only) |
| `LowLimit` | `string?` | Minimum allowed value |
| `HighLimit` | `string?` | Maximum allowed value |
| `PdoMapping` | `bool` | Can be mapped to PDO |
| `SrdoMapping` | `bool` | Can be mapped to SRDO |
| `SubObjects` | `Dictionary<byte, CanOpenSubObject>` | Sub-objects (ARRAY/RECORD) |
| `ObjectLinks` | `List<ushort>` | Linked object indices |
| `ObjFlags` | `uint` | Object flags bitfield |
| `UploadFile` | `string?` | DOMAIN upload payload file reference (DCF) |
| `DownloadFile` | `string?` | DOMAIN download payload file reference (DCF) |

---

### `NodelistProject`

| Property | Type | Description |
|----------|------|-------------|
| `Networks` | `List<NetworkTopology>` | List of network topologies |
| `AdditionalSections` | `Dictionary<string, Dictionary<string, string>>` | Unknown sections |

---

### `NetworkTopology`

| Property | Type | Description |
|----------|------|-------------|
| `NetName` | `string?` | Network name |
| `NetRefd` | `string?` | Network reference |
| `EdsBaseName` | `string?` | Base path for EDS/DCF files |
| `Nodes` | `Dictionary<byte, NetworkNode>` | Nodes keyed by node ID |

---

### `NetworkNode`

| Property | Type | Description |
|----------|------|-------------|
| `NodeId` | `byte` | Node address (1–127) |
| `Present` | `bool` | Physically present in the network |
| `Name` | `string?` | Human-readable node name |
| `Refd` | `string?` | Node reference |
| `DcfFileName` | `string?` | Associated DCF file name |

---

### `ApplicationProcess`

Populated when reading XDD/XDC files that contain an `ApplicationProcess` element (CiA 311 §6.4.5).

| Property | Type | Description |
|----------|------|-------------|
| `ParameterList` | `List<ApParameter>` | Device parameters (mandatory when element present) |
| `DataTypeList` | `ApDataTypeList?` | Complex type definitions (arrays, structs, enums, derived) |
| `FunctionTypeList` | `List<ApFunctionType>` | Function type definitions |
| `FunctionInstanceList` | `ApFunctionInstanceList?` | Function instances |
| `TemplateList` | `ApTemplateList?` | Parameter and allowed-value templates |
| `ParameterGroupList` | `List<ApParameterGroup>` | Parameter groups for HMI classification |

See [[Reading and Writing XDD/XDC Files|Reading-and-Writing-XDD-XDC-Files]] for full usage examples.

---

## Extension Methods (`ObjectDictionaryExtensions`)

```csharp
using EdsDcfNet.Extensions;
```

### Lookup and string values

| Method | Returns | Description |
|--------|---------|-------------|
| `GetObject(ushort index)` | `CanOpenObject?` | Get object by index, null if not found |
| `GetSubObject(ushort index, byte subIndex)` | `CanOpenSubObject?` | Get sub-object, null if not found |
| `GetParameterValue(ushort index)` | `string?` | ParameterValue, else DefaultValue; null if missing |
| `GetParameterValue(ushort index, byte subIndex)` | `string?` | Same for a sub-object (`$NODEID` left unevaluated) |
| `SetParameterValue(ushort index, string value)` | `bool` | Set textual value; `false` if not found |
| `SetParameterValue(ushort index, byte subIndex, string value)` | `bool` | Set textual sub-object value; `false` if not found |

### Typed values (v1.11.0)

| Method | Returns | Description |
|--------|---------|-------------|
| `GetParameterValueAsObject(ushort index, byte? subIndex = null, byte? nodeId = null)` | `object?` | Converted value (or `null` if missing); type follows `DataType` |
| `GetParameterValue<T>(ushort index, byte? subIndex = null, byte? nodeId = null)` | `T` | Strongly typed value; throws if missing or wrong `T` |
| `SetParameterValue(ushort index, object value)` | `bool` | Format and set by `DataType`; `false` if object missing |
| `SetParameterValue(ushort index, byte subIndex, object value)` | `bool` | Same for a sub-object |

Notes:
- The second positional argument is always the sub-index; pass `nodeId` by name for object-level typed reads.
- Missing / zero `DataType` → `InvalidOperationException`. REAL32/REAL64 must be finite.
- DOMAIN (`0x000F`) and TIME types are not supported for typed conversion — use `UploadFile` / `DownloadFile` for DOMAIN.
- See [[Object Dictionary|Object-Dictionary#typed-value-access-v1110]] for the full data-type mapping and exception table.

### Queries

| Method | Returns | Description |
|--------|---------|-------------|
| `GetObjectsByType(ObjectCategory category)` | `IEnumerable<CanOpenObject>` | Filter by Mandatory/Optional/Manufacturer |
| `GetPdoCommunicationParameters(bool transmit)` | `IEnumerable<CanOpenObject>` | TPDO (0x1800–) or RPDO (0x1400–) com params |
| `GetPdoMappingParameters(bool transmit)` | `IEnumerable<CanOpenObject>` | TPDO (0x1A00–) or RPDO (0x1600–) mappings |

---

## `CanOpenValueConverter`

```csharp
using EdsDcfNet.Utilities;

object Parse(string value, ushort dataType, byte? nodeId = null)
string Format(object value, ushort dataType)
```

Low-level conversion between EDS/DCF textual values and .NET types for a given CANopen data type index. Used internally by the typed OD extensions; call directly when you already have a string/`DataType` pair outside an `ObjectDictionary` entry.

---

## `CanOpenNodeId`

```csharp
using EdsDcfNet;

CanOpenNodeId.MinValue        // 1
CanOpenNodeId.MaxValue        // 127
CanOpenNodeId.RangeDescription // "1..127"
CanOpenNodeId.IsInRange(nodeId)
```

Public Node-ID range constants and helper (CiA 306: 1..127). Validation messages reference `RangeDescription`.

---

## Data-Type Metadata (`CanOpenDataType`, v1.13.0)

`CanOpenDataType` exposes CiA 301 (§7.4.7) data-type index constants and lookup helpers for the raw `ushort` values stored in `CanOpenObject.DataType` / `CanOpenSubObject.DataType`:

```csharp
using EdsDcfNet;

CanOpenDataType.Unsigned32   // 0x0007 — full constant set for all standard types
CanOpenDataType.Boolean      // 0x0001
// … INTEGER8…INTEGER64, UNSIGNED8…UNSIGNED64, REAL32, REAL64,
//   VISIBLE_STRING, OCTET_STRING, UNICODE_STRING,
//   TIME_OF_DAY, TIME_DIFFERENCE, DOMAIN, INTEGER24/40/48/56, UNSIGNED24/40/48/56

ushort dataType = od.GetObject(0x1000)?.DataType ?? 0; // Device Type: UNSIGNED32

CanOpenDataType.IsStandardType(dataType);  // true
CanOpenDataType.TryGetBitLength(dataType); // 32; null for variable-length types
CanOpenDataType.IsSigned(dataType);        // false
CanOpenDataType.IsUnsigned(dataType);      // true
CanOpenDataType.GetName(dataType);         // "UNSIGNED32", or null when unknown
```

`TryGetBitLength` is the single source of truth for fixed bit widths and backs `CanOpenValueConverter`'s conversion widths, so consumers get the same answer the library uses internally. It returns `null` for variable-length types (`VISIBLE_STRING`, `OCTET_STRING`, `UNICODE_STRING`, `DOMAIN`), reserved codes, and manufacturer-specific or unknown types (`0x0040` and above) — do not assume a fixed width when the result is `null`.

### `CanOpenObjectType` Constants (v1.13.0)

The CiA 306 object-type codes are public constants so consumers can compare `CanOpenObject.ObjectType` values without re-implementing the table:

```csharp
CanOpenObjectType.Null      // 0x00
CanOpenObjectType.Domain    // 0x02
CanOpenObjectType.DefType   // 0x05
CanOpenObjectType.DefStruct // 0x06
CanOpenObjectType.Var       // 0x07
CanOpenObjectType.Array     // 0x08
CanOpenObjectType.Record    // 0x09
```

---

## Thread Safety

- **Entry points are safe for concurrent use.** `CanOpenFile.Eds` / `.Dcf` / `.Cpj` / `.Xdd` / `.Xdc` and their `Read*` / `Write*` / `Validate` operations may be called from multiple threads or async flows simultaneously. The operation objects are stateless singletons whose delegates construct a fresh reader/writer per call, and `StrictParsing` / diagnostics state is scoped per call via `AsyncLocal`.
- **Models are not thread-safe.** `ElectronicDataSheet`, `DeviceConfigurationFile`, `NodelistProject`, `ObjectDictionary`, etc. are plain mutable objects. Do not mutate a model while it is being written, validated, or converted; give each thread its own model instance.
- **Caller-owned streams and files are not synchronized.** Concurrent calls must each use their own stream and target distinct paths — sharing one stream races its position, and concurrent writes to the same path can throw a sharing `IOException`.
- **Options may be shared.** `CanOpenFileOptions` and `CanOpenWriteOptions` are immutable (`init`-only) and can be reused across threads.

---

## Exceptions

| Exception | Namespace | Description |
|-----------|-----------|-------------|
| `EdsParseException` | `EdsDcfNet.Exceptions` | Parse error with optional `LineNumber`, `SectionName`, and stable `Code` (v1.13.0) |
| `EdsWriteException` | `EdsDcfNet.Exceptions` | EDS write error with optional `SectionName` |
| `DcfWriteException` | `EdsDcfNet.Exceptions` | DCF write error with optional `SectionName` |
| `CpjWriteException` | `EdsDcfNet.Exceptions` | CPJ write error with optional `SectionName` |
| `XddWriteException` | `EdsDcfNet.Exceptions` | XDD write error with optional `SectionName` |
| `XdcWriteException` | `EdsDcfNet.Exceptions` | XDC write error with optional `SectionName` |
| `ModelValidationException` | `EdsDcfNet.Exceptions` | Model failed validation; exposes `Issues` collection |

---

## See Also

- [[Getting Started|Getting-Started]]
- [[Migration Guide|Migration-Guide]]
- [[Reading EDS Files|Reading-EDS-Files]]
- [[Reading and Writing DCF Files|Reading-and-Writing-DCF-Files]]
- [[Reading and Writing XDD/XDC Files|Reading-and-Writing-XDD-XDC-Files]]
- [[Working with CPJ Files|Working-with-CPJ-Files]]
- [[EDS to DCF Conversion|EDS-to-DCF-Conversion]]
- [[Object Dictionary|Object-Dictionary]]
- [[Error Handling|Error-Handling]]
