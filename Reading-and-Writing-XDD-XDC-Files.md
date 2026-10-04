# Reading and Writing XDD/XDC Files

**XDD** (XML Device Description) and **XDC** (XML Device Configuration) are the CiA 311 XML equivalents of the INI-based EDS and DCF formats:

| Format | INI equivalent | Description |
|--------|----------------|-------------|
| XDD | EDS | XML device description template |
| XDC | DCF | XML device configuration for a specific node |

XDD/XDC files use a well-defined XML schema and may contain an additional `ApplicationProcess` element that describes device parameters independently of the communication layer (CiA 311 §6.4.5).

---

## Reading an XDD File

```csharp
using EdsDcfNet;

// Read from file
var xdd = CanOpenFile.Xdd.ReadFile("device.xdd");

// Read from string
string content = File.ReadAllText("device.xdd");
var xdd = CanOpenFile.Xdd.ReadString(content);
```

`Xdd.ReadFile` returns an `ElectronicDataSheet` — the same model used for EDS files. All device info, object dictionary, and modular device properties are populated exactly as with EDS.

---

## Reading an XDC File

```csharp
using EdsDcfNet;

// Read from file
var xdc = CanOpenFile.Xdc.ReadFile("configured_device.xdc");

// Read from string
string content = File.ReadAllText("device.xdc");
var xdc = CanOpenFile.Xdc.ReadString(content);
```

`Xdc.ReadFile` returns a `DeviceConfigurationFile` — the same model used for DCF files. The `DeviceCommissioning` section (node ID, baud rate, node name) is populated from the XDC commissioning data.

```csharp
Console.WriteLine($"Node ID:  {xdc.DeviceCommissioning.NodeId}");
Console.WriteLine($"Baudrate: {xdc.DeviceCommissioning.Baudrate} kbit/s");
```

---

## Writing an XDD File

```csharp
// Write to file
CanOpenFile.Xdd.WriteFile(xdd, "device_output.xdd");

// Write to string
string xddContent = CanOpenFile.Xdd.WriteToString(xdd);
```

---

## Writing an XDC File

```csharp
// Write to file
CanOpenFile.Xdc.WriteFile(xdc, "configured_output.xdc");

// Write to string
string xdcContent = CanOpenFile.Xdc.WriteToString(xdc);
```

> **XDC commissioning semantics (v1.12.0):** the XDC writer only emits the `deviceCommissioning` element when commissioning data is actually present. An *omitted* (all-default/empty) `DeviceCommissioning` is not written at all, and DCF-only keys (`NodeRefd`, `NetRefd`) are intentionally excluded from XDC output per CiA 311. Non-omitted commissioning with a `NodeId` outside 1–127 fails during serialization.
>
> **nodeID and baud rate (v1.15.0):** `nodeID` accepts the `xsd:unsignedByte` lexical space (surrounding whitespace and a leading `+`; a `0x` form stays a lenient tolerance). `actualBaudRate` `100 Kbps` sets `DeviceCommissioning.Baudrate` to 100. `100 Kbps` and `auto-baudRate` are known values of `supportedBaudRate` and `baudRate/@defaultValue` (`BaudRates.BaudRate100`, `BaudRates.AutoBaudRate`). An unknown baud string is still `XDD_UNKNOWN_BAUD_RATE`. `actualBaudRate` is a free string: a schema-valid value the model cannot hold (`auto-baudRate`, a `networkNumber` above `uint`) is reported and left at 0 in both modes, and the original text is kept until `Baudrate` or `NetNumber` changes.

---

## ApplicationProcess (CiA 311 §6.4.5)

XDD/XDC files may include an `ApplicationProcess` element describing device parameters at the application level, independently of the CANopen object dictionary. This is populated in the `ElectronicDataSheet.ApplicationProcess` property.

`ApplicationProcess` is `null` when:
- The source was an EDS file (not XDD/XDC)
- The XDD/XDC file contains no `ApplicationProcess` element

### Checking for ApplicationProcess

```csharp
var xdd = CanOpenFile.Xdd.ReadFile("device.xdd");

if (xdd.ApplicationProcess is { } ap)
{
    Console.WriteLine($"Parameters: {ap.ParameterList.Count}");
    Console.WriteLine($"Function types: {ap.FunctionTypeList.Count}");
}
else
{
    Console.WriteLine("No ApplicationProcess element present.");
}
```

### Iterating Parameters

```csharp
var xdd = CanOpenFile.Xdd.ReadFile("device.xdd");

if (xdd.ApplicationProcess is { } ap)
{
    foreach (var param in ap.ParameterList)
    {
        // GetDisplayName() prefers English, falls back to first available language
        var name = param.LabelGroup.GetDisplayName() ?? param.UniqueId;
        Console.WriteLine($"Parameter: {name}");
        Console.WriteLine($"  UniqueId:   {param.UniqueId}");
        Console.WriteLine($"  Access:     {param.Access}");
        Console.WriteLine($"  Persistent: {param.Persistent}");

        if (param.ActualValue is { } av)
            Console.WriteLine($"  ActualValue: {av.Value}");

        if (param.DefaultValue is { } dv)
            Console.WriteLine($"  DefaultValue: {dv.Value}");

        if (param.AllowedValues is { } allowed)
        {
            foreach (var v in allowed.Values)
                Console.WriteLine($"  Allowed: {v.Value}");
            foreach (var r in allowed.Ranges)
                Console.WriteLine($"  Range: {r.MinValue?.Value} – {r.MaxValue?.Value}");
        }
    }
}
```

### Inspecting Data Type Definitions

```csharp
if (xdd.ApplicationProcess?.DataTypeList is { } dtl)
{
    foreach (var enumType in dtl.Enums)
        Console.WriteLine($"Enum type: {enumType.Name}");

    foreach (var arrayType in dtl.Arrays)
        Console.WriteLine($"Array type: {arrayType.Name}");

    foreach (var structType in dtl.Structs)
        Console.WriteLine($"Struct type: {structType.Name}");
}
```

### Inspecting Function Types

```csharp
if (xdd.ApplicationProcess is { } ap)
{
    foreach (var funcType in ap.FunctionTypeList)
    {
        Console.WriteLine($"Function type: {funcType.UniqueId}");
    }

    if (ap.FunctionInstanceList is { } instances)
    {
        Console.WriteLine($"Function instances: {instances.Instances.Count}");
    }
}
```

### Parameter Groups

```csharp
if (xdd.ApplicationProcess is { } ap)
{
    foreach (var group in ap.ParameterGroupList)
    {
        var groupName = group.LabelGroup.GetDisplayName() ?? group.UniqueId;
        Console.WriteLine($"Group: {groupName}");
    }
}
```

---

## ApplicationProcess Model Reference

### `ApplicationProcess`

| Property | Type | Description |
|----------|------|-------------|
| `ParameterList` | `List<ApParameter>` | Device parameters (mandatory when element is present) |
| `DataTypeList` | `ApDataTypeList?` | Complex data type definitions (arrays, structs, enums, derived types) |
| `FunctionTypeList` | `List<ApFunctionType>` | Function type definitions |
| `FunctionInstanceList` | `ApFunctionInstanceList?` | Function instances at ApplicationProcess level |
| `TemplateList` | `ApTemplateList?` | Parameter and allowed-value templates |
| `ParameterGroupList` | `List<ApParameterGroup>` | Parameter groups for HMI classification |

### `ApParameter`

| Property | Type | Description |
|----------|------|-------------|
| `UniqueId` | `string` | Unique XML ID |
| `Access` | `string` | `const`, `read`, `write`, `readWrite`, `readWriteInput`, `readWriteOutput`, `noAccess` |
| `Support` | `string?` | `mandatory`, `optional`, or `conditional` |
| `Persistent` | `bool` | Whether value persists after power failure |
| `Offset` | `string?` | Engineering-unit offset |
| `Multiplier` | `string?` | Engineering-unit multiplier |
| `LabelGroup` | `ApLabelGroup` | Multilingual names/descriptions |
| `TypeRef` | `ApTypeRef?` | Data type reference |
| `ActualValue` | `ApParameterValue?` | Current value |
| `DefaultValue` | `ApParameterValue?` | Default value |
| `SubstituteValue` | `ApParameterValue?` | Substitute value (used in fault states) |
| `AllowedValues` | `ApAllowedValues?` | Allowed values and/or ranges |
| `Unit` | `ApUnit?` | Engineering unit |
| `Properties` | `List<ApProperty>` | Vendor-specific additional properties |
| `VariableRefs` | `List<ApVariableRef>` | References to interface variables |

### `ApLabelGroup`

| Method/Property | Description |
|-----------------|-------------|
| `Labels` | Localized `label` elements |
| `Descriptions` | Localized `description` elements |
| `TextRefs` | External text resource references |
| `GetDisplayName()` | Returns first English label, or first available label; `null` if none |
| `IsEmpty` | `true` when no labels, descriptions, or refs are present |

### `ApDataTypeList`

| Property | Type | Description |
|----------|------|-------------|
| `Arrays` | `List<ApArrayType>` | Array type definitions |
| `Structs` | `List<ApStructType>` | Struct type definitions |
| `Enums` | `List<ApEnumType>` | Enum type definitions |
| `Derived` | `List<ApDerivedType>` | Derived type definitions |
| `IsEmpty` | `bool` | `true` when no types are defined |

---

## XDD/XDC vs EDS/DCF

| Feature | EDS/DCF | XDD/XDC |
|---------|---------|---------|
| Format | INI text | XML |
| Standard | CiA DS 306 v1.4 | CiA 311 v1.1 |
| Object Dictionary | Yes | Yes |
| DeviceCommissioning | DCF only | XDC only |
| `ApplicationProcess` | Not present | Optional (§6.4.5) |
| Schema validation | n/a | XSD-based |
| Round-trip | `AdditionalSections` plus `RemainingEntries` | Modelled elements, plus unmodelled content written back in the namespaces the CiA 311 schema requires |

---

## Full XDD Workflow Example

```csharp
using EdsDcfNet;

// 1. Read XDD
var xdd = CanOpenFile.Xdd.ReadFile("device.xdd");

Console.WriteLine($"Device: {xdd.DeviceInfo.ProductName}");
Console.WriteLine($"Objects: {xdd.ObjectDictionary.Objects.Count}");

// 2. Check ApplicationProcess
if (xdd.ApplicationProcess is { } ap)
{
    Console.WriteLine($"Parameters: {ap.ParameterList.Count}");
    foreach (var param in ap.ParameterList)
    {
        Console.WriteLine($"  {param.LabelGroup.GetDisplayName() ?? param.UniqueId}");
    }
}

// 3. Convert to XDC (node-specific configuration)
var xdc = CanOpenFile.Eds.ConvertToDcf(xdd, nodeId: 5, baudrate: 500, nodeName: "MySensor");

// 4. Write as XDC
CanOpenFile.Xdc.WriteFile(xdc, "device_node5.xdc");

// or as DCF (interoperable with EDS/DCF tools)
CanOpenFile.Dcf.WriteFile(xdc, "device_node5.dcf");
```

---

## File version, identity, and feature flags (v1.15.0)

`fileVersion` is a free `xsd:string`. `EdsFileInfo.FileVersion` holds the major component when the text starts with a number, or stays at its default when no number can be derived. Anything that is not the plain decimal spelling of that byte is kept in `FileVersionText` and written back while `FileVersion` is unchanged. Strict mode does not reject the text; it reports `XDD_FILE_VERSION_MAJOR_MINOR` or `XDD_FILE_VERSION_NOT_NUMERIC`. A present but empty `fileVersion` is kept. EDS and DCF writers ignore `FileVersionText`.

`DeviceInfo.OrderNumbers` (`DeviceOrderNumber.Value`, `ReadOnly`, default `true`) is the ordered list of `orderNumber` elements. While it is not empty the XDD/XDC writer emits that list and `OrderCode` affects only EDS/DCF. `DeviceInfo.Versions` (`DeviceVersion.Type` of `Software` / `Firmware` / `Hardware`, `Value`, `ReadOnly`) is the ordered `version` list. While it is not empty, `RevisionNumber` does not affect XDD/XDC output. An unknown `versionType` is `XDD_UNKNOWN_VERSION_TYPE`.

Feature flags that have no EDS/DCF key, all on `DeviceInfo`: `SelfStartingDevice`, `SdoRequestingDevice`, `FlyingMaster`, `SdoManager`, `ConfigurationManager`, `LayerSettingServiceMaster`. The INI writers do not emit them.

`[Comments]` lines round-trip as XML comments. A line that is not valid in XML, or whose number is outside 1..65535, is left out of an unvalidated XDD/XDC write and reported as `XDD_COMMENT_LINE_NOT_REPRESENTABLE` on a validated write.

The reader places object 1018h in `MandatoryObjects`, consistent with `CanOpenValidationOptions.RequireMandatoryEntries`.

File times are written as `xsd:time`. A required attribute that the model cannot fill (for example an empty `fileCreationDate`) is omitted; a validated XDD/XDC write reports `XDD_FILE_CREATION_DATE_MISSING`, `XDD_FILE_DATE_INVALID`, or `XDD_FILE_TIME_INVALID`. `objFlags` is four-digit `xsd:hexBinary` (bits 0..2 defined, bits 3..31 reserved: `XDD_OBJ_FLAGS_RESERVED_BITS`).

## `uniqueIDRef` (v1.15.0)

`CanOpenObject.UniqueIdRef` and `CanOpenSubObject.UniqueIdRef` hold the CiA 311 `uniqueIDRef`. When the object omits `dataType`, `lowLimit`, `highLimit`, `accessType`, or `defaultValue`, the reader fills them from the referenced `ApplicationProcess` parameter: a direct simple type or `dataTypeIDRef`, `access`, `defaultValue`, one unambiguous `allowedValues` range, and `label` for `ParameterName` only when `name` is missing. An attribute that is present on the object wins. `noAccess` is not copied onto `AccessType`. `variableRef` and `templateIDRef` are reported (`XDD_UNIQUE_ID_REF_INDIRECT`) and not followed. A reference that does not match a parameter is `XDD_UNRESOLVED_UNIQUE_ID_REF`.

The writer emits `uniqueIDRef` again only while a parameter with that id still exists. While the reference is emitted, `dataType`, limits, `accessType`, and `defaultValue` are omitted when they still match that parameter.

## dynamicChannel (v1.15.0)

See [[Reading EDS Files|Reading-EDS-Files#dynamic-channels-v1150]]. On XDD/XDC, `accessType` is `readOnly`, `writeOnly`, or `readWriteOutput`. Lenient mode also accepts the EDS short forms; strict mode rejects them. `addressOffset` is `xsd:hexBinary` with no fixed length. A value that does not fit in 32 bits is reported (`XDD_ADDRESS_OFFSET_EXCEEDS_UINT32`) and left at 0 in both modes; the original text is kept until `PPOffset` changes.

## Other XDD/XDC write behavior (v1.15.0)

- Elements are placed in the namespaces the CiA 311 schema requires (`http://www.canopen.org/xml/1.1`, prefix `co` on the document element). Unmodelled content is written back with the names it had when read.
- A model with no `DeviceFunction` is written as the smallest schema-valid one: one characteristic named "Product name" (language `en`) whose content is `DeviceInfo.ProductName`. The reader recognizes exactly that content and does not keep it, so a later change of `ProductName` is what gets written next.
- Enum values are written after the type's labels and before its simple-type element. Nested parameter groups are written before `parameterRef` children.
- A read follows a BOM when one is present; otherwise the encoding in the XML declaration. Set `CanOpenFileOptions.Encoding` to override the declaration. `CanOpenWriteOptions.NewLine` is the line ending between elements.

---

## Error Handling

```csharp
using EdsDcfNet.Exceptions;

try
{
    var xdd = CanOpenFile.Xdd.ReadFile("device.xdd");
}
catch (EdsParseException ex)
{
    Console.WriteLine($"Parse error: {ex.Message}");
    Console.WriteLine($"Section: {ex.SectionName}");
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"File not found: {ex.FileName}");
}
```

---

## See Also

- [[Reading EDS Files|Reading-EDS-Files]]
- [[Reading and Writing DCF Files|Reading-and-Writing-DCF-Files]]
- [[EDS to DCF Conversion|EDS-to-DCF-Conversion]]
- [[Working with CPJ Files|Working-with-CPJ-Files]]
- [[API Reference|API-Reference]]
- [[Error Handling|Error-Handling]]
