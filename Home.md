# EdsDcfNet Wiki

**EdsDcfNet** is a zero-dependency C# .NET library for reading and writing CANopen device description files. It supports a documented subset of **CiA 306-1 v1.4.0**, **CiA 306-3** and **CiA 311 v1.1.0**.

> Latest release · [EdsDcfNet v1.18.0](https://github.com/dborgards/eds-dcf-net/releases/tag/v1.18.0) · December 13, 2026 · [Tagged commit `f3792b8`](https://github.com/dborgards/eds-dcf-net/commit/f3792b8110a7145e36422bf88360f92cfe087aa0)
>
> The wiki also covers [`main` at `b45f56c`](https://github.com/dborgards/eds-dcf-net/commit/b45f56ccdfa319c8582b3c68878e724cfca5e59d). Features added after v1.18.0 are marked below.

[![NuGet Version](https://img.shields.io/nuget/v/EdsDcfNet)](https://www.nuget.org/packages/EdsDcfNet)
[![Build Status](https://github.com/dborgards/eds-dcf-net/actions/workflows/build.yml/badge.svg)](https://github.com/dborgards/eds-dcf-net/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## What is EdsDcfNet?

CANopen is a communication protocol for industrial automation systems. EdsDcfNet supports five file formats for describing devices, configuring nodes and organizing networks.

| File Type | Format | Description |
|-----------|--------|-------------|
| **EDS** (Electronic Data Sheet) | INI | Template describing a device's communication capabilities and configurable parameters |
| **DCF** (Device Configuration File) | INI | Configured instance of an EDS for a specific network node (contains concrete values, node ID, baud rate) |
| **CPJ** (Nodelist Project) | INI | Network topology file listing all nodes in a CANopen network (CiA 306-3) |
| **XDD** (XML Device Description) | XML | CiA 311 XML equivalent of EDS; supports structured `ApplicationProcess` model |
| **XDC** (XML Device Configuration) | XML | CiA 311 XML equivalent of DCF; configured instance including commissioning data |

Use EdsDcfNet to read and write these formats, edit the Object Dictionary and create a configured DCF or XDC from a device description. Start with [[Getting Started|Getting-Started]] or [[check an EDS or DCF from the command line|Command-Line-Checker]].

### What's New in v1.18.0

- **Check an EDS or DCF against its device profile.** Run `edsdcf-check --profiles device.eds` or set `CanOpenIniValidationOptions.IncludeProfileValidation = true` for CiA 401 I/O and CiA 408 hydraulic devices. See [[Device Profile Checks|Device-Profile-Checks]] for sample files and how to interpret `PRF001`–`PRF004`.
- **Preserve SRDO mapping declarations.** `SrdoMappingSpecified` distinguishes a missing key from an explicit `SRDOMapping=0` on objects and sub-objects. If your code assigns `SrdoMapping = false`, check the [[migration notes|Migration-Guide#upgrading-from-v117x-to-v1180]] before upgrading.

### On main after v1.18.0

The checker adds **CiA 402 drive checks**, extends CiA 401 and 408 coverage, checks selected factory PDO mappings for all three profiles and accepts `--version`. See [[additional checks on main|Device-Profile-Checks#additional-checks-on-main]] to run the source examples.

---

## Key Features

| Feature | Description |
|---------|-------------|
| Read & Write EDS | Parse and generate Electronic Data Sheets |
| Read & Write DCF | Process and create Device Configuration Files |
| Read & Write CPJ | Parse and create Nodelist Project files |
| Read & Write XDD | CiA 311 XML Device Description (with `ApplicationProcess` support) |
| Read & Write XDC | CiA 311 XML Device Configuration |
| EDS → DCF/XDC Conversion | One-call conversion with node ID and baud rate |
| Model Validation | Validate commissioning values and OD consistency before writing |
| Stream & Async I/O | Read/write from streams with sync and async overloads |
| Type-Safe Models | Fully typed models for all CANopen objects |
| Typed OD Values | Read/write OD entries as .NET types via `DataType` conversion |
| Parse Diagnostics (v1.13) | Report every lenient-mode repair via `Read*WithDiagnostics` |
| Strict Parsing (v1.12) | Opt-in `StrictParsing` fails fast on malformed tokens instead of coercing |
| Data-Type Metadata (v1.13) | CiA 301 bit lengths, signedness, and names via `CanOpenDataType` |
| Strong-Named Assembly (v1.13) | `EdsDcfNet.dll` carries a strong name since 1.13.0 |
| Encoding and NewLine (v1.15) | `CanOpenFileOptions.Encoding`, `CanOpenWriteOptions.Encoding`, `CanOpenWriteOptions.NewLine` |
| Unknown-key round-trip (v1.15) | `RemainingEntries` and `SectionRemainingEntries` |
| Opt-in CiA 306 validation (v1.14–v1.15) | `CanOpenValidationOptions` rule sets, including `Strict` |
| Typed ApplicationProcess | Programmatic access to CiA 311 §6.4.5 parameters and indirect references |
| Typed XDD profiles (v1.16) | Device functions, indicators, and device/network module management |
| Raw INI validation (v1.16) | Line-aware EDS/DCF source checks through `CanOpenIniValidator` |
| Command-line checker (v1.17) | EDS/DCF validation for scripts and CI with text, JSON and SARIF output |
| Device profile checks (v1.18) | Opt-in CiA 401 and 408 rules for EDS/DCF source files |
| SRDO mapping declarations (v1.18) | Preserve omitted, denied and permitted mappings through EDS/DCF reads, writes and conversion |
| Modular Devices | Bus couplers with pluggable I/O modules |
| Zero Dependencies | No external NuGet packages required |
| .NET Standard 2.0 | Runs on .NET Framework 4.6.1+, .NET Core 2.0+, Unity, Xamarin |
| CiA 306 / CiA 311 subset | Documented support, with schema checks in the test suite |

---

## Quick Navigation

### Getting Started
- [[Installation and Setup|Getting-Started]]
- [[Quick Start Examples|Getting-Started#quick-start]]
- [[Migration Guide|Migration-Guide]] — upgrade from legacy `Read*` / `Write*` facade methods

### Working with Files
- [[Reading EDS Files|Reading-EDS-Files]]
- [[Writing EDS Files|Reading-EDS-Files#writing-eds-files]]
- [[Reading and Writing DCF Files|Reading-and-Writing-DCF-Files]]
- [[Working with CPJ Files|Working-with-CPJ-Files]]
- [[Reading and Writing XDD/XDC Files|Reading-and-Writing-XDD-XDC-Files]]
- [[EDS to DCF Conversion|EDS-to-DCF-Conversion]]

### Object Dictionary
- [[Object Dictionary Access|Object-Dictionary]]
- [[Typed Value Access|Object-Dictionary#typed-value-access-v1110]]
- [[Data-Type Metadata|API-Reference#data-type-metadata-canopendatatype-v1130]]
- [[Extension Methods|Object-Dictionary#extension-methods]]
- [[SRDO Mapping Declarations|Object-Dictionary#srdo-mapping-declarations]]

### Reference
- [[API Reference|API-Reference]]
- [[Command-line Checker|Command-Line-Checker]]
- [[Device Profile Checks|Device-Profile-Checks]]
- [[Error Handling|Error-Handling]]
- [[Parse Diagnostics|Error-Handling#parse-diagnostics-v1130]]
- [[Glossary|Glossary]]

### Development
- [[Architecture|Architecture]]
- [[Contributing|Contributing]]

---

## Five-Minute Example

```csharp
using EdsDcfNet;

// 1. Read an EDS file
var eds = CanOpenFile.Eds.ReadFile("device.eds");
Console.WriteLine($"Device: {eds.DeviceInfo.ProductName}");

// 2. Convert to DCF for node 3 at 500 kbit/s
var dcf = CanOpenFile.Eds.ConvertToDcf(eds, nodeId: 3, baudrate: 500, nodeName: "SensorModule");

// 3. Save the DCF (with optional pre-write validation)
CanOpenFile.Dcf.WriteFile(dcf, "sensor_node3.dcf", CanOpenWriteOptions.Validated);
```

---

## Installation

```
dotnet add package EdsDcfNet
```

Or via NuGet Package Manager: search for **EdsDcfNet**.

---

## Requirements

| Scenario | Requirement |
|----------|-------------|
| Using the NuGet package | .NET Standard 2.0 compatible runtime (.NET Framework 4.6.1+, .NET Core 2.0+, .NET 5+, Unity, Xamarin) |
| Running `edsdcf-check` | .NET 10 or later |
| Building from source | .NET SDK 11.0.101 with latest patch roll-forward (`global.json`), C# `LangVersion=latest` |

---

## License

MIT — see [LICENSE](https://github.com/dborgards/eds-dcf-net/blob/main/LICENSE)

## Specification

The library covers selected parts of CiA 306-1 and 306-3 for INI files and CiA 311 for XML files. See [[Device Profile Checks|Device-Profile-Checks]] for the additional static checks available for EDS and DCF. They cannot establish full device conformance.

---

## Earlier releases

### What's New in v1.17.0

- **Check EDS and DCF files from the command line.** The new `EdsDcfNet.Checker` .NET tool runs as `edsdcf-check`. It scans files or directories and produces text, JSON or SARIF reports for CI. See [[Command-line Checker|Command-Line-Checker]].
- **Choose what counts as an INI validation error.** Look up rules in `CanOpenValidationRuleCatalog`, override their severities, or include reader diagnostics and model findings in the same report. See [[Rule catalog and severity overrides|API-Reference#rule-catalog-and-severity-overrides-v1170]].
- **Allow warnings on validated writes.** With `ValidateBeforeWrite = true`, set `AllowWarnings = true` to write a model with warnings. If errors occur, the exception lists only the errors. See [[Write options|API-Reference#canopenwriteoptions]].
- **Apply the DOMAIN sub-index default.** Set `ApplyDomainDataTypeDefault = true` to read a missing or blank EDS/DCF sub-index `DataType` as `0x000F`. Reading and writing the inferred value preserves the omission. See [[DOMAIN sub-index defaults|Reading-EDS-Files#domain-sub-index-defaults]].

### What's New in v1.16.0

- **Typed XDD/XDC profiles** — edit `DeviceManager`, `DeviceFunctions`, and `NetworkModuleManagement` on EDS/DCF models, including characteristics, standards, pictures, dictionaries, LEDs, and module interfaces/ranges. These are live typed views over preserved XML. See [[Reading and Writing XDD/XDC Files|Reading-and-Writing-XDD-XDC-Files#typed-device-and-module-profiles-v1160]].
- **Indirect parameter references** — `uniqueIDRef` now resolves parameter/allowed-values templates, nested function-instance variables, and scalar structure/array member paths. Unresolvable or ambiguous chains report `XDD_UNRESOLVED_INDIRECT_UNIQUE_ID_REF` in lenient mode and throw in strict mode. See [[XDD/XDC references|Reading-and-Writing-XDD-XDC-Files#uniqueidref-v1150]].
- **Validation APIs** — `CanOpenWriteOptions.ValidationOptions` selects opt-in checks for validated writes. `ValidationIssue.Severity` adds `Error` / `Warning`. `CanOpenIniValidator.ValidateString` / `ValidateFile` validate raw EDS/DCF source with line-aware findings. See [[API Reference|API-Reference#raw-ini-validation-v1160]].
- **Round-trip preservation** — retained INI sections return before the next generated section they preceded in the source; CPJ topology section names survive round-trip. Unapplied DCF compact lists, additional XML profiles, comments, processing instructions, and separate network-profile file metadata are preserved. See the format guides for boundaries.
- **Flags and XML checks** — sub-object `ObjFlags` is read and written in INI and XML. Validated XDD/XDC writes check XML lexical values, including IDs, references, language tags, enumerations, and numeric declarations, without running a full XSD validator.
- **File writes and tools** — read-only destinations are rejected before writing, with an inner `UnauthorizedAccessException` on the format write exception. `[Tools] Items` accepts an Unsigned32 count and loads existing `[ToolN]` sections in numeric order, including numbers above 255. File-write atomicity depends on the runtime and filesystem; see [[API Reference|API-Reference#file-write-guarantees]].

### What's New in v1.15.0

- **Encoding** — `CanOpenFileOptions.Encoding` and `CanOpenWriteOptions.Encoding` cover EDS, DCF, CPJ, XDD, and XDC. The default write is still UTF-8 without a BOM. An INI read with `Encoding` left unset tries strict UTF-8 and, when that fails, decodes the same bytes as ISO-8859-1 and reports `INI_DECODED_AS_ISO_8859_1`. XDD/XDC follow a byte-order mark, otherwise the encoding named by the XML declaration, otherwise UTF-8. An explicit encoding does not fall back to ISO-8859-1; invalid bytes fail the read with `EdsParseException` and code `INVALID_ENCODED_BYTES` in both lenient and strict mode. String overloads ignore the read encoding. See [[API Reference|API-Reference#options-types]].
- **Line endings** — `CanOpenWriteOptions.NewLine` accepts only `"\n"` and `"\r\n"`. Any other value throws `ArgumentException` when the property is set. The default remains `Environment.NewLine`.
- **Unknown keys on round-trip** — a key inside a known section that the reader does not map is kept, in file order, on that object's `RemainingEntries` (`OrderedStringDictionary`). Sections that have no object of their own (object lists, `[DummyUsage]`, `[Tools]`, module sections, and compact name/value lists) use `SectionRemainingEntries`; wholly unparsed sections stay in `AdditionalSections`. Writers emit those entries after the keys they generate; a generated key wins. An object section that is not in the object lists is preserved and reported as `INI_UNLISTED_OBJECT_SECTION`. See [[Reading EDS Files|Reading-EDS-Files#parsing-details]].
- **`PPOffset` and XDD dynamic channels** — `DynamicChannelSegment.PPOffsetAddressDifference` (`uint?`) holds the optional CiA 306-3 address difference (`PPOffset = offset, addressDifference`). XDD/XDC ignore that second value. `maxNumber` and `bitAlignment` map to `MaxNumber` and `BitAlignment`. See [[Reading EDS Files|Reading-EDS-Files#dynamic-channels-v1150]].
- **Opt-in validation** — `CanOpenValidationOptions` adds `CheckObjectListRanges`, `RequireIso646`, `CheckLineLength`, and `CheckObjectListEntries` on top of the v1.14.0 sets. `CanOpenValidationOptions.Strict` turns every set on. Default `Validate` and `CanOpenWriteOptions.Validated` keep the historic checks. See [[API Reference|API-Reference#model-validation]].
- **XDD/XDC model** — `EdsFileInfo.FileVersionText` keeps a free-form `fileVersion`. `BaudRates` adds `BaudRate100` (`100 Kbps`) and `AutoBaudRate`. `DeviceInfo.OrderNumbers` (`DeviceOrderNumber`) and `Versions` (`DeviceVersion` / `DeviceVersionType`) round-trip order numbers and SW/FW/HW versions. CANopen feature flags on `DeviceInfo`: `SelfStartingDevice`, `SdoRequestingDevice`, `FlyingMaster`, `SdoManager`, `ConfigurationManager`, `LayerSettingServiceMaster`. `CanOpenObject.UniqueIdRef` and `CanOpenSubObject.UniqueIdRef` are filled from the referenced application-process parameter when the object omits the attribute, and the reference is written back. The reader lists 1018h in `MandatoryObjects`. See [[Reading and Writing XDD/XDC Files|Reading-and-Writing-XDD-XDC-Files]].
- **CPJ topology** — `NetworkTopology.RemainingEntries` keeps unknown topology keys and `NodeXName` / `NodeXRefd` / `NodeXDCFName` entries that have no loaded `NodeXPresent` (diagnostic `CPJ_NODE_ENTRY_WITHOUT_PRESENT`; strict mode does not throw). `Nodes` is hexadecimal. Reserved `NodeXPresent` values are reported as `CPJ_RESERVED_NODE_PRESENT`. See [[Working with CPJ Files|Working-with-CPJ-Files]].
- **Writes** — `WriteFile` / `WriteFileAsync` normally serialize to a temporary file and then replace the target; see [[file-write guarantees|API-Reference#file-write-guarantees]] for runtime and filesystem limits. A null model throws `ArgumentNullException`. On Unix the existing file mode is kept, and a symbolic link is written through to its target. INI writers reject text that would not survive a read-back (C0 controls, a tab outside a value, leading or trailing whitespace, and the separators `=`, `[`, `]`, or a key that starts with `;`) by throwing the format's write exception. Those exceptions share the `WriteException` base.
- **EDS → DCF** — when `FileInfo.FileName` is missing or whitespace, `ConvertToDcf` sets `Description` to `DCF generated from EDS` (otherwise `DCF generated from {FileName}`). Typed `OCTET_STRING` values are formatted as hex bytes without a `0x` prefix; an empty `byte[]` is still `"0x"`. See [[EDS to DCF Conversion|EDS-to-DCF-Conversion]].

### What's New in v1.14.0

- **`[DeviceComissioning]`** — the DCF writer emits the CiA 306-1 spelling (one `m`). The reader still accepts `[DeviceCommissioning]`. When both sections are present, the normative spelling is read and the other is kept in `AdditionalSections` (`INI_DUPLICATE_DEVICE_COMMISSIONING`).
- **`$NODEID` formulas** — several `+` offsets are summed (`$NODEID+0x200+1`), with an overflow check on the total. A single `-` offset stays supported. Mixed `+`/`-` and empty terms are rejected. See [[EDS to DCF Conversion|EDS-to-DCF-Conversion#nodeid-formula-evaluation]].
- **Sub-indexes** — the reader keeps every sub-index section from `00h` through `FFh`, including sections above `SubNumber`. `SubNumber` counts described sub-indexes including `00h` and excluding `FFh`.
- **Lenient numeric keys** — a malformed `ObjectType`, `DataType`, `SubNumber`, `CompactSubObj`, `ObjFlags`, or object-list index no longer aborts a lenient EDS/DCF read. The object is kept, the absent-key default is applied, and a `ParseDiagnostic` is reported. `StrictParsing` still throws `EdsParseException` with the same code.
- **Opt-in CiA 306 checks** — `CanOpenValidationOptions.CheckSubNumberCount`, `CheckValueRanges` (`$NODEID` uses the DCF node-ID, or node-IDs 1 and 127 in an EDS), and `RequireMandatoryEntries` (objects 1000h, 1001h, and 1018h must be present and listed in `MandatoryObjects`). All three are off by default.

### What's New in v1.13.0

- **Parse diagnostics channel** — `Read*WithDiagnostics` methods return the parsed model *and* every lenient-mode repair as a `ParseDiagnostic` (stable machine-readable codes, severity, path, line, raw vs. coerced value). Ideal for import UIs and device-file validators. See [[Error Handling|Error-Handling#parse-diagnostics-v1130]].
- **`CanOpenDataType` metadata API** — CiA 301 data-type index constants plus `TryGetBitLength`, `IsSigned` / `IsUnsigned`, `IsStandardType`, and `GetName`; `CanOpenObjectType` object-type constants are now public too. See [[API Reference|API-Reference#data-type-metadata-canopendatatype-v1130]].
- **Strong-named assembly** — `EdsDcfNet.dll` is strong-named as of 1.13.0. .NET (Core) 5+ consumers: no change. .NET Framework consumers: rebuild against 1.13.0 (no source changes required).
- **Thread-safety contract** — format entry points are safe for concurrent use; models remain mutable and per-thread. See [[API Reference|API-Reference#thread-safety]].
- `EdsParseException` now carries a stable, machine-readable `Code` matching the diagnostic codes.

**v1.12.0** introduced opt-in `CanOpenFileOptions.StrictParsing` (lenient coercions fail fast with `EdsParseException`), CompactSubObj expansion into individual sub-objects, and `SubNumber` emission/validation. **v1.11.0** added typed OD value access and `$NODEID` evaluation on typed getters. See [[Object Dictionary|Object-Dictionary]], [[Migration Guide|Migration-Guide]], and the [CHANGELOG](https://github.com/dborgards/eds-dcf-net/blob/main/CHANGELOG.md).
