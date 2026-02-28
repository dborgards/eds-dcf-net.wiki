# Getting Started

This page walks you through installing EdsDcfNet and using it for the first time.

---

## Installation

### NuGet Package Manager (CLI)

```bash
dotnet add package EdsDcfNet
```

### Package Manager Console (Visual Studio)

```powershell
Install-Package EdsDcfNet
```

### PackageReference (`.csproj`)

```xml
<PackageReference Include="EdsDcfNet" Version="*" />
```

---

## Requirements

| Scenario | Requirement |
|----------|-------------|
| **Consuming the NuGet package** | Any .NET Standard 2.0 compatible runtime:<br>• .NET Framework 4.6.1 or higher<br>• .NET Core 2.0 or higher<br>• .NET 5, 6, 7, 8, 9, 10<br>• Unity, Xamarin, Mono |
| **Building from source** | .NET SDK 10.0+, C# 13.0 |

EdsDcfNet has **zero external dependencies** — installing the package is all you need.

---

## Quick Start

### Reading an EDS File

```csharp
using EdsDcfNet;

var eds = CanOpenFile.ReadEds("device.eds");

Console.WriteLine($"Product:  {eds.DeviceInfo.ProductName}");
Console.WriteLine($"Vendor:   {eds.DeviceInfo.VendorName}");
Console.WriteLine($"Order:    {eds.DeviceInfo.OrderCode}");
Console.WriteLine($"Objects:  {eds.ObjectDictionary.Objects.Count}");
```

### Writing an EDS File

```csharp
using EdsDcfNet;

var eds = CanOpenFile.ReadEds("device.eds");
eds.FileInfo.FileRevision++;

CanOpenFile.WriteEds(eds, "device_updated.eds");
```

### Reading a DCF File

```csharp
using EdsDcfNet;

var dcf = CanOpenFile.ReadDcf("configured_device.dcf");

Console.WriteLine($"Node ID:   {dcf.DeviceCommissioning.NodeId}");
Console.WriteLine($"Baudrate:  {dcf.DeviceCommissioning.Baudrate} kbit/s");
Console.WriteLine($"Node Name: {dcf.DeviceCommissioning.NodeName}");
```

### Converting EDS to DCF

```csharp
using EdsDcfNet;

var eds = CanOpenFile.ReadEds("device.eds");
var dcf = CanOpenFile.EdsToDcf(eds, nodeId: 2, baudrate: 500, nodeName: "MyDevice");

CanOpenFile.WriteDcf(dcf, "device_node2.dcf");
```

### Reading an XDD File (CiA 311 XML)

```csharp
using EdsDcfNet;

// Read XDD file — returns the same ElectronicDataSheet model as ReadEds
var xdd = CanOpenFile.ReadXdd("device.xdd");

Console.WriteLine($"Device: {xdd.DeviceInfo.ProductName}");
Console.WriteLine($"Vendor: {xdd.DeviceInfo.VendorName}");

// Optional: access the typed ApplicationProcess model (CiA 311 §6.4.5)
if (xdd.ApplicationProcess is { } ap)
{
    foreach (var param in ap.ParameterList)
    {
        var name = param.LabelGroup.GetDisplayName() ?? param.UniqueId;
        Console.WriteLine($"Parameter: {name}");
    }
}
```

### Reading an XDC File (CiA 311 XML)

```csharp
using EdsDcfNet;

// Read XDC file — returns the same DeviceConfigurationFile model as ReadDcf
var xdc = CanOpenFile.ReadXdc("configured_device.xdc");

Console.WriteLine($"Node ID:  {xdc.DeviceCommissioning.NodeId}");
Console.WriteLine($"Baudrate: {xdc.DeviceCommissioning.Baudrate} kbit/s");
```

### Working with Nodelist Projects (CPJ)

```csharp
using EdsDcfNet;
using EdsDcfNet.Models;

// Read an existing CPJ
var cpj = CanOpenFile.ReadCpj("nodelist.cpj");

foreach (var network in cpj.Networks)
{
    Console.WriteLine($"Network: {network.NetName}");
    foreach (var node in network.Nodes.Values)
    {
        Console.WriteLine($"  Node {node.NodeId}: {node.Name} → {node.DcfFileName}");
    }
}

// Create a new CPJ
var project = new NodelistProject();
project.Networks.Add(new NetworkTopology
{
    NetName = "Production Line 1",
    Nodes =
    {
        [2] = new NetworkNode { NodeId = 2, Present = true, Name = "PLC",       DcfFileName = "plc.dcf" },
        [3] = new NetworkNode { NodeId = 3, Present = true, Name = "IO Module", DcfFileName = "io.dcf"  }
    }
});
CanOpenFile.WriteCpj(project, "network.cpj");
```

### Writing XDD / XDC Files

```csharp
// Write to XDD/XDC file
CanOpenFile.WriteXdd(xdd, "device_output.xdd");
CanOpenFile.WriteXdc(xdc, "configured_output.xdc");

// Write to string
string xddContent = CanOpenFile.WriteXddToString(xdd);
string xdcContent = CanOpenFile.WriteXdcToString(xdc);
```

---

## Working with Strings (No File System)

All read/write operations are available in string form — useful for testing, in-memory processing, or environments without a file system:

```csharp
// Parse from string
string edsContent = File.ReadAllText("device.eds");
var eds = CanOpenFile.ReadEdsFromString(edsContent);

// Write to string
string dcfContent = CanOpenFile.WriteDcfToString(dcf);

// Parse CPJ from string
var cpj = CanOpenFile.ReadCpjFromString(cpjContent);

// Write CPJ to string
string cpjContent = CanOpenFile.WriteCpjToString(project);
```

---

## Next Steps

- [[Reading EDS Files|Reading-EDS-Files]] — detailed EDS parsing
- [[Reading and Writing DCF Files|Reading-and-Writing-DCF-Files]] — full DCF workflow
- [[Reading and Writing XDD/XDC Files|Reading-and-Writing-XDD-XDC-Files]] — CiA 311 XML formats and ApplicationProcess
- [[Working with CPJ Files|Working-with-CPJ-Files]] — network topology
- [[Object Dictionary|Object-Dictionary]] — access and modify OD entries
- [[EDS to DCF Conversion|EDS-to-DCF-Conversion]] — conversion options
- [[API Reference|API-Reference]] — complete method list
