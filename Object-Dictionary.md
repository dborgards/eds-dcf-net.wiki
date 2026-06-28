# Object Dictionary

The **Object Dictionary (OD)** is the central data structure of every CANopen device. Each entry is addressed by a 16-bit index and an optional 8-bit sub-index. EdsDcfNet provides both direct dictionary access and convenient extension methods.

---

## Object Dictionary Structure

```
ObjectDictionary
├── MandatoryObjects    — List<ushort>  indices of mandatory objects
├── OptionalObjects     — List<ushort>  indices of optional objects
├── ManufacturerObjects — List<ushort>  indices of manufacturer-specific objects (0x2000–0x5FFF)
├── Objects             — Dictionary<ushort, CanOpenObject>   all objects by index
└── DummyUsage          — Dictionary<ushort, bool>            dummy object flags
```

### Index Ranges

| Range | Category |
|-------|----------|
| `0x1000`–`0x1FFF` | Communication profile objects (mandatory + optional) |
| `0x2000`–`0x5FFF` | Manufacturer-specific objects |
| `0x6000`–`0x9FFF` | Standardized device profile objects |

---

## Object Types

| Code | Name | Description |
|------|------|-------------|
| `0x00` | NULL | Object with no data |
| `0x02` | DOMAIN | Arbitrary-length binary data (e.g. firmware) |
| `0x05` | DEFTYPE | Standard or vendor-specific data type definition |
| `0x06` | DEFSTRUCT | Structure type definition |
| `0x07` | VAR | Single variable |
| `0x08` | ARRAY | Array with homogeneous sub-objects |
| `0x09` | RECORD | Structure with heterogeneous sub-objects |

---

## Access Types

| Enum | String | Meaning |
|------|--------|---------|
| `ReadOnly` | `ro` | Read only |
| `WriteOnly` | `wo` | Write only |
| `ReadWrite` | `rw` | Read and write |
| `ReadWriteInput` | `rwr` | Read/write, process input |
| `ReadWriteOutput` | `rww` | Read/write, process output |
| `Constant` | `const` | Constant, not modifiable |

> **Note:** Parsing of unknown or invalid `AccessType` values is intentionally tolerant and falls back to `ReadOnly` to maximize interoperability with non-compliant files.

---

## Direct Dictionary Access

```csharp
var od = dcf.ObjectDictionary;

// Check if object exists
bool exists = od.Objects.ContainsKey(0x1017);

// Get an object
if (od.Objects.TryGetValue(0x1017, out var heartbeat))
{
    Console.WriteLine($"[0x1017] {heartbeat.ParameterName}");
    Console.WriteLine($"  Type:    0x{heartbeat.ObjectType:X2}");     // 0x07 (VAR)
    Console.WriteLine($"  DataType: 0x{heartbeat.DataType:X4}");
    Console.WriteLine($"  Access:  {heartbeat.AccessType}");           // ReadWrite
    Console.WriteLine($"  Default: {heartbeat.DefaultValue}");         // "0"
    Console.WriteLine($"  Value:   {heartbeat.ParameterValue}");       // "1000" (DCF only)
    Console.WriteLine($"  PDO:     {heartbeat.PdoMapping}");
}

// Iterate all objects
foreach (var (index, obj) in od.Objects)
{
    Console.WriteLine($"[0x{index:X4}] {obj.ParameterName}");
}
```

---

## Accessing Sub-Objects

ARRAY and RECORD objects contain sub-objects addressed by sub-index:

```csharp
// Sub-index 0 = number of entries
// Sub-index 1, 2, ... = the actual sub-objects
if (od.Objects.TryGetValue(0x1800, out var tpdoCom)) // TPDO Communication Parameter
{
    // Sub-index 0: number of sub-objects
    if (tpdoCom.SubObjects.TryGetValue(0x00, out var count))
        Console.WriteLine($"Sub-count: {count.DefaultValue}");

    // Sub-index 1: COB-ID
    if (tpdoCom.SubObjects.TryGetValue(0x01, out var cobId))
        Console.WriteLine($"COB-ID: {cobId.ParameterValue ?? cobId.DefaultValue}");

    // Sub-index 2: Transmission type
    if (tpdoCom.SubObjects.TryGetValue(0x02, out var txType))
        Console.WriteLine($"Tx type: {txType.ParameterValue}");
}

// Iterate all sub-objects
foreach (var (subIdx, sub) in tpdoCom.SubObjects)
{
    Console.WriteLine($"  [{subIdx:X2}] {sub.ParameterName} = {sub.ParameterValue}");
}
```

---

## Extension Methods

Add `using EdsDcfNet.Extensions;` for convenient access:

```csharp
using EdsDcfNet.Extensions;

var od = dcf.ObjectDictionary;
```

### Getting Objects and Sub-Objects

```csharp
// Null-safe — returns null if not found
CanOpenObject? obj = od.GetObject(0x1017);
CanOpenSubObject? sub = od.GetSubObject(0x1800, subIndex: 0x01);

if (obj != null)
    Console.WriteLine(obj.ParameterName);
```

### Reading Values

```csharp
// Returns ParameterValue if set, otherwise null
string? value = od.GetParameterValue(0x1017);
string? subValue = od.GetParameterValue(0x1800, subIndex: 0x01);
```

### Writing Values

```csharp
// Returns true if the object was found and value was set
bool ok = od.SetParameterValue(0x1017, "1000");

// For sub-objects
bool ok2 = od.SetParameterValue(0x1800, subIndex: 0x02, "255");
```

`SetParameterValue` returns `false` (and does not throw) if the object or sub-object does not exist.

---

## Filtering by Category

```csharp
using EdsDcfNet.Extensions;

// Get all mandatory objects
var mandatory = od.GetObjectsByType(ObjectCategory.Mandatory);

// Get all optional objects
var optional = od.GetObjectsByType(ObjectCategory.Optional);

// Get manufacturer-specific objects
var manufacturer = od.GetObjectsByType(ObjectCategory.Manufacturer);
```

---

## PDO Objects

```csharp
using EdsDcfNet.Extensions;

// TPDO communication parameters (0x1800–0x19FF)
var tpdoCom = od.GetPdoCommunicationParameters(transmit: true);
foreach (var obj in tpdoCom)
    Console.WriteLine($"TPDO com 0x{obj.Index:X4}: {obj.ParameterName}");

// RPDO communication parameters (0x1400–0x15FF)
var rpdoCom = od.GetPdoCommunicationParameters(transmit: false);

// TPDO mapping objects (0x1A00–0x1BFF)
var tpdoMap = od.GetPdoMappingParameters(transmit: true);

// RPDO mapping objects (0x1600–0x17FF)
var rpdoMap = od.GetPdoMappingParameters(transmit: false);
```

---

## Common CANopen Objects

| Index | Name | Type |
|-------|------|------|
| `0x1000` | Device Type | VAR (UNSIGNED32) |
| `0x1001` | Error Register | VAR (UNSIGNED8) |
| `0x1008` | Manufacturer Device Name | VAR (VISIBLE_STRING) |
| `0x1017` | Producer Heartbeat Time | VAR (UNSIGNED16) |
| `0x1018` | Identity Object | RECORD |
| `0x1400`–`0x15FF` | RPDO Communication Parameters | RECORD |
| `0x1600`–`0x17FF` | RPDO Mapping Parameters | ARRAY |
| `0x1800`–`0x19FF` | TPDO Communication Parameters | RECORD |
| `0x1A00`–`0x1BFF` | TPDO Mapping Parameters | ARRAY |

---

## Modifying an Object Dictionary Entry

```csharp
using EdsDcfNet;
using EdsDcfNet.Extensions;

var dcf = CanOpenFile.Dcf.ReadFile("device.dcf");
var od = dcf.ObjectDictionary;

// Read the current heartbeat value
string? current = od.GetParameterValue(0x1017);
Console.WriteLine($"Current heartbeat: {current} ms");

// Set a new value
od.SetParameterValue(0x1017, "2000");

// Verify
Console.WriteLine($"New heartbeat: {od.GetParameterValue(0x1017)} ms");

// Save
CanOpenFile.Dcf.WriteFile(dcf, "device_modified.dcf");
```

---

## See Also

- [[Reading EDS Files|Reading-EDS-Files]]
- [[Reading and Writing DCF Files|Reading-and-Writing-DCF-Files]]
- [[EDS to DCF Conversion|EDS-to-DCF-Conversion]]
- [[API Reference|API-Reference]]
- [[Glossary|Glossary]]
