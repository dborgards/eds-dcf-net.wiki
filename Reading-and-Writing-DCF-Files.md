# Reading and Writing DCF Files

A **Device Configuration File (DCF)** is a configured instance of an EDS file. It adds commissioning data (node ID, baud rate, node name) and concrete `ParameterValue` entries for each configurable object.

---

## Reading a DCF File

```csharp
using EdsDcfNet;

// Read from file
var dcf = CanOpenFile.Dcf.ReadFile("configured_device.dcf");

// Read from string
string content = File.ReadAllText("device.dcf");
var dcf = CanOpenFile.Dcf.ReadString(content);
```

---

## The `DeviceConfigurationFile` Model

`Dcf.ReadFile` returns a `DeviceConfigurationFile`, which extends the EDS model with commissioning data:

```
DeviceConfigurationFile
├── FileInfo              — [FileInfo] section
├── DeviceInfo            — [DeviceInfo] section
├── ObjectDictionary      — OD with ParameterValue entries per object
├── DeviceCommissioning   — [DeviceCommissioning] section (node ID, baud rate)
├── ConnectedModules      — [ConnectedModules] (modular devices)
├── Comments              — [Comments] (optional)
├── SupportedModules      — [ModuleInfo] (optional)
├── DynamicChannels       — [DynamicChannels] (optional)
├── Tools                 — [ToolInfo] sections (optional)
└── AdditionalSections    — unknown/vendor-specific sections
```

---

## Accessing Commissioning Data

```csharp
var dcf = CanOpenFile.Dcf.ReadFile("device_node3.dcf");
var comm = dcf.DeviceCommissioning;

Console.WriteLine($"Node ID:      {comm.NodeId}");          // 3
Console.WriteLine($"Baudrate:     {comm.Baudrate} kbit/s"); // 500
Console.WriteLine($"Node Name:    {comm.NodeName}");        // "SensorModule"
Console.WriteLine($"Network Name: {comm.NetworkName}");
Console.WriteLine($"Net Number:   {comm.NetNumber}");
Console.WriteLine($"LSS Serial:   {comm.LssSerialNumber}");
Console.WriteLine($"Manager:      {comm.CANopenManager}");
```

---

## Accessing Parameter Values

DCF objects carry a `ParameterValue` in addition to the `DefaultValue` from EDS:

```csharp
var dcf = CanOpenFile.Dcf.ReadFile("device.dcf");

// Direct object access
if (dcf.ObjectDictionary.Objects.TryGetValue(0x1017, out var heartbeat))
{
    Console.WriteLine($"Default:   {heartbeat.DefaultValue}");   // "0"
    Console.WriteLine($"Parameter: {heartbeat.ParameterValue}"); // "1000"
    Console.WriteLine($"Denotation: {heartbeat.Denotation}");   // optional label
}

// Sub-object parameter values
if (dcf.ObjectDictionary.Objects.TryGetValue(0x1800, out var tpdoCom))
{
    if (tpdoCom.SubObjects.TryGetValue(0x01, out var cobId))
    {
        Console.WriteLine($"COB-ID: {cobId.ParameterValue}"); // e.g. "$NODEID+0x180"
    }
}
```

---

## Modifying Parameter Values

Use the extension methods for a clean, type-safe API:

```csharp
using EdsDcfNet.Extensions;

var dcf = CanOpenFile.Dcf.ReadFile("device.dcf");
var od = dcf.ObjectDictionary;

// String access — exact textual control; falls back to DefaultValue when reading
bool ok = od.SetParameterValue(0x1017, "1000");
bool ok2 = od.SetParameterValue(0x1800, subIndex: 0x02, "255");
string? value = od.GetParameterValue(0x1017);
string? subValue = od.GetParameterValue(0x1800, subIndex: 0x02);

// Typed access (v1.11.0) — converts according to each entry's DataType
ushort heartbeat = od.GetParameterValue<ushort>(0x1017);
od.SetParameterValue(0x1017, (object)(ushort)500);
uint mapping = od.GetParameterValue<uint>(0x1A00, 0x01);
od.SetParameterValue(0x1A00, 0x01, (object)0x60000108U);
```

See [[Object Dictionary|Object-Dictionary#typed-value-access-v1110]] for data-type mapping, `$NODEID` evaluation, and exception behavior.

---

## Writing a DCF File

```csharp
// Write to file (UTF-8 without BOM)
CanOpenFile.Dcf.WriteFile(dcf, "output.dcf");

// Write to string (for inspection, HTTP responses, etc.)
string dcfContent = CanOpenFile.Dcf.WriteToString(dcf);
Console.WriteLine(dcfContent);
```

**Output encoding:** UTF-8 without BOM. This is ASCII-compatible for standard content and preserves Unicode characters in vendor names and descriptions.

> **Node ID validation (v1.12.0):** writing a DCF whose commissioning section carries a `NodeId` outside the valid range 1–127 is rejected. Use `CanOpenWriteOptions.Validated` to catch commissioning and OD consistency problems before output.

---

## Full Round-Trip Example

```csharp
using EdsDcfNet;
using EdsDcfNet.Extensions;

// Read
var dcf = CanOpenFile.Dcf.ReadFile("original.dcf");

// Modify (typed or string — both write ParameterValue)
dcf.ObjectDictionary.SetParameterValue(0x1017, (object)(ushort)500); // Heartbeat: 500 ms
dcf.ObjectDictionary.SetParameterValue(0x1018, 0x01, (object)0x1234U); // Vendor ID
dcf.DeviceCommissioning.NodeName = "UpdatedName";

// Write back
CanOpenFile.Dcf.WriteFile(dcf, "modified.dcf");
```

**Round-trip fidelity:** Unknown and vendor-specific sections are stored in `AdditionalSections` and written back unchanged — no data is lost.

---

## Updating File Metadata

When writing a modified DCF, update the file metadata:

```csharp
using System.Globalization;

dcf.FileInfo.ModificationDate = DateTime.UtcNow.ToString("MM-dd-yyyy", CultureInfo.InvariantCulture);
dcf.FileInfo.ModificationTime = DateTime.UtcNow.ToString("hh:mmtt", CultureInfo.InvariantCulture);
dcf.FileInfo.ModifiedBy = "MyTool v1.0";

CanOpenFile.Dcf.WriteFile(dcf, "device_updated.dcf");
```

---

## DCF vs EDS: Key Differences

| Property | EDS (`ElectronicDataSheet`) | DCF (`DeviceConfigurationFile`) |
|----------|-----------------------------|---------------------------------|
| `DeviceCommissioning` | Not present | Always present (node ID, baud rate) |
| `ParameterValue` on objects | Not present | Present for configured objects |
| `Denotation` on objects | Not present | Optional label per object |
| `ConnectedModules` | Not present | Present for modular devices |
| Purpose | Template for any node | Configured for one specific node |

---

## Error Handling

```csharp
using EdsDcfNet.Exceptions;

try
{
    var dcf = CanOpenFile.Dcf.ReadFile("device.dcf");
}
catch (EdsParseException ex)
{
    Console.WriteLine($"Parse error in section [{ex.SectionName}]: {ex.Message}");
}

try
{
    CanOpenFile.Dcf.WriteFile(dcf, "output.dcf");
}
catch (DcfWriteException ex)
{
    Console.WriteLine($"Write error: {ex.Message}");
}
```

---

## See Also

- [[Reading EDS Files|Reading-EDS-Files]]
- [[EDS to DCF Conversion|EDS-to-DCF-Conversion]]
- [[Object Dictionary|Object-Dictionary]]
- [[Working with CPJ Files|Working-with-CPJ-Files]]
- [[Error Handling|Error-Handling]]
