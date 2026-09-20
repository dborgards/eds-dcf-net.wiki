# Reading EDS Files

An **Electronic Data Sheet (EDS)** is an INI-format file that describes the communication capabilities and configurable parameters of a CANopen device. It serves as a template — not a configured instance.

---

## Basic Usage

```csharp
using EdsDcfNet;

// Read from file
var eds = CanOpenFile.Eds.ReadFile("device.eds");

// Read from string (useful for testing or in-memory processing)
string content = File.ReadAllText("device.eds");
var eds = CanOpenFile.Eds.ReadString(content);
```

---

## Writing EDS Files

You can serialize an `ElectronicDataSheet` back to disk or to a string:

```csharp
using EdsDcfNet;

var eds = CanOpenFile.Eds.ReadFile("device.eds");
eds.FileInfo.FileRevision++;

// Write to file
CanOpenFile.Eds.WriteFile(eds, "device_updated.eds");

// Write to string
string edsContent = CanOpenFile.Eds.WriteToString(eds);
```

`Eds.WriteFile` preserves unknown/vendor-specific sections from `AdditionalSections` to keep round-trip fidelity.

---

## The `ElectronicDataSheet` Model

`Eds.ReadFile` returns an `ElectronicDataSheet` object with the following structure:

```
ElectronicDataSheet
├── FileInfo            — [FileInfo] section
├── DeviceInfo          — [DeviceInfo] section (always present)
├── ObjectDictionary    — [MandatoryObjects], [OptionalObjects], [ManufacturerObjects] + all object sections
├── Comments            — [Comments] section (optional)
├── SupportedModules    — [ModuleInfo] (optional, modular devices)
├── DynamicChannels     — [DynamicChannels] (optional, CiA 302-4)
├── Tools               — [ToolInfo] sections (optional)
└── AdditionalSections  — all unknown/vendor-specific sections (preserved for round-trip fidelity)
```

---

## Accessing Device Information

```csharp
var eds = CanOpenFile.Eds.ReadFile("device.eds");

// File metadata
Console.WriteLine(eds.FileInfo.FileName);         // "device.eds"
Console.WriteLine(eds.FileInfo.FileVersion);      // 1
Console.WriteLine(eds.FileInfo.CreatedBy);        // "Vendor Tool 2.0"
Console.WriteLine(eds.FileInfo.CreationDate);     // "02-21-2026"

// Device identity
Console.WriteLine(eds.DeviceInfo.VendorName);     // "Acme Corp"
Console.WriteLine(eds.DeviceInfo.ProductName);    // "IO Module 8DI"
Console.WriteLine($"0x{eds.DeviceInfo.VendorNumber:X8}"); // "0x00001234"
Console.WriteLine($"0x{eds.DeviceInfo.ProductNumber:X8}");

// CANopen capabilities
Console.WriteLine(eds.DeviceInfo.NrOfRxPdo);      // 4
Console.WriteLine(eds.DeviceInfo.NrOfTxPdo);      // 2
Console.WriteLine(eds.DeviceInfo.LssSupported);   // true/false
Console.WriteLine(eds.DeviceInfo.SimpleBootUpSlave); // true

// Supported baud rates
var br = eds.DeviceInfo.SupportedBaudRates;
Console.WriteLine(br.BaudRate125);   // true
Console.WriteLine(br.BaudRate250);   // true
Console.WriteLine(br.BaudRate500);   // true
Console.WriteLine(br.BaudRate1000);  // false
```

---

## Accessing the Object Dictionary

```csharp
var eds = CanOpenFile.Eds.ReadFile("device.eds");
var od = eds.ObjectDictionary;

// Object index lists
Console.WriteLine($"Mandatory: {od.MandatoryObjects.Count}");
Console.WriteLine($"Optional:  {od.OptionalObjects.Count}");
Console.WriteLine($"Manufacturer: {od.ManufacturerObjects.Count}");

// Access an individual object by index
if (od.Objects.TryGetValue(0x1000, out var deviceType))
{
    Console.WriteLine($"[0x1000] {deviceType.ParameterName}");   // "Device Type"
    Console.WriteLine($"  ObjectType: 0x{deviceType.ObjectType:X2}"); // 0x07 (VAR)
    Console.WriteLine($"  DataType:   0x{deviceType.DataType:X4}");   // 0x0007 (UNSIGNED32)
    Console.WriteLine($"  Access:     {deviceType.AccessType}");      // ReadOnly
    Console.WriteLine($"  Default:    {deviceType.DefaultValue}");
}

// Iterate all objects
foreach (var (index, obj) in od.Objects)
{
    Console.WriteLine($"[0x{index:X4}] {obj.ParameterName}");
}
```

---

## Accessing Sub-Objects (ARRAY / RECORD)

Objects of type ARRAY or RECORD contain sub-objects addressed by a sub-index:

```csharp
// Example: 0x1800 = Transmit PDO Communication Parameter (RECORD)
if (od.Objects.TryGetValue(0x1800, out var tpdoCom))
{
    foreach (var (subIdx, sub) in tpdoCom.SubObjects)
    {
        Console.WriteLine($"  [{subIdx:X2}] {sub.ParameterName} = {sub.DefaultValue}");
    }
}

// Sub-index 0 is the number of entries, sub-index 1 is the COB-ID, etc.
```

---

## PDO Mapping Objects

```csharp
using EdsDcfNet.Extensions;

var od = eds.ObjectDictionary;

// Get all TPDO communication parameter objects (0x1800–0x19FF)
var tpdoComParams = od.GetPdoCommunicationParameters(transmit: true);
foreach (var obj in tpdoComParams)
{
    Console.WriteLine($"TPDO[0x{obj.Index:X4}]: {obj.ParameterName}");
}

// Get all RPDO mapping objects (0x1600–0x17FF)
var rpdoMappings = od.GetPdoMappingParameters(transmit: false);
```

---

## Modular Devices

For modular CANopen devices (bus couplers with pluggable I/O modules):

```csharp
var eds = CanOpenFile.Eds.ReadFile("bus_coupler.eds");

Console.WriteLine($"Supported modules: {eds.SupportedModules.Count}");
foreach (var module in eds.SupportedModules)
{
    Console.WriteLine($"  Module: {module.ModuleName}");
    Console.WriteLine($"  Version: {module.ModuleVersion}");
    Console.WriteLine($"  OD objects: {module.FixedObjects.Count}");
}
```

---

## Parsing Details

| Aspect | Behavior |
|--------|----------|
| **Number formats** | Decimal (`42`), hexadecimal (`0x1A00`), octal (`0177`) all supported |
| **$NODEID formulas** | Stored as-is in EDS; evaluated during `ConvertToDcf` |
| **Unknown sections** | Preserved in `AdditionalSections` — no data loss |
| **CompactSubObj** | Compact sub-object definitions are expanded into individual sub-objects synthesized from the parent template (v1.12.0) |
| **FileInfo section** | Optional — if missing, `FileInfo` properties have default values |
| **FileVersion / FileRevision** | Parsed as decimal like XDD — zero-padded values such as `010` parse as `10` (v1.12.0) |
| **DeviceInfo section** | Mandatory — missing section throws `EdsParseException` |
| **Case sensitivity** | Section and key lookups are case-insensitive |
| **Encoding** | UTF-8 (ASCII-compatible for standard content) |
| **Malformed tokens** | Lenient by default (see [[Error Handling|Error-Handling#error-tolerance-strategy]]); opt into `StrictParsing` or use `Read*WithDiagnostics` (v1.12.0 / v1.13.0) |

---

## Error Handling

```csharp
using EdsDcfNet.Exceptions;

try
{
    var eds = CanOpenFile.Eds.ReadFile("device.eds");
}
catch (EdsParseException ex)
{
    Console.WriteLine($"Parse error: {ex.Message}");
    Console.WriteLine($"Section: {ex.SectionName}");
    Console.WriteLine($"Line:    {ex.LineNumber}");
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"File not found: {ex.FileName}");
}
```

See [[Error Handling|Error-Handling]] for the full error handling guide.

---

## See Also

- [[Reading and Writing DCF Files|Reading-and-Writing-DCF-Files]]
- [[EDS to DCF Conversion|EDS-to-DCF-Conversion]]
- [[Object Dictionary|Object-Dictionary]]
- [[API Reference|API-Reference]]
