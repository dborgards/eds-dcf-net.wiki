# Glossary

Terms used in EdsDcfNet, CANopen, and CiA DS 306.

---

## A

**ApplicationProcess**
A model element in CiA 311 XDD/XDC files (§6.4.5) that describes device parameters at the application level, independently of the communication protocol. Includes a parameter list, data type definitions, function types, function instances, and parameter groups. Represented as `ElectronicDataSheet.ApplicationProcess` (`null` for EDS files).

**AccessType**
The access permission for an Object Dictionary entry. Values: `ro` (read only), `wo` (write only), `rw` (read/write), `rwr` (read/write input), `rww` (read/write output), `const` (constant).

**ARRAY**
An Object Dictionary object type (0x08) containing homogeneous sub-objects (all the same data type). Sub-index 0 holds the number of entries; sub-indexes 1–N hold the values.

---

## B

**Baudrate / Baud Rate**
The transmission speed on the CAN bus. Typical values: 10, 20, 50, 125, 250, 500, 800, 1000 kbit/s. In CiA DS 306 terminology, usually expressed in kbit/s.

**Bus Coupler**
A modular CANopen device that serves as a carrier for pluggable I/O modules. The bus coupler provides the CANopen interface; the modules provide the I/O points.

---

## C

**CAN (Controller Area Network)**
A serial bus system for networking embedded control units. Originally developed by Bosch, widely used in automotive and industrial automation.

**CANopen**
A communication protocol and device profile family built on top of CAN, standardized by CiA. Defines how devices communicate, how their parameters are structured, and how networks are configured.

**CANopen Safety**
An extension to CANopen for safety-critical applications, defined in EN 50325-5. Adds safety-relevant data objects (SRDOs).

**CiA (CAN in Automation e.V.)**
International manufacturer and user association that maintains the CANopen specifications.

**CiA 311**
The CiA specification for XML Device Descriptions (XDD) and XML Device Configurations (XDC). Defines an XML-schema-based alternative to the INI-based EDS/DCF formats, including the `ApplicationProcess` model for application-level parameter description (§6.4.5).

**CiA DS 306**
The CiA specification for Electronic Data Sheets (EDS) and Device Configuration Files (DCF) for CANopen devices. EdsDcfNet implements version 1.4.0 (December 15, 2021).

**CompactPDO**
A compact storage format for PDO value and denotation information defined in sections like `[Comments]` or dedicated compact PDO sections.

**CompactSubObj**
A compact representation of sub-objects where not every sub-object needs to be defined individually in a separate INI section. The parser expands these automatically.

**CPJ (Nodelist Project)**
A CiA 306-3 file format (INI-based, same syntax as EDS/DCF) describing the complete network topology of a CANopen system: all nodes, their node IDs, and their associated DCF files.

**`CanOpenDataType`**
Static helper class (v1.13.0) exposing the CiA 301 (§7.4.7) data-type index constants (`Boolean`, `Unsigned32`, …) and lookup helpers for the raw `ushort` codes stored in `CanOpenObject.DataType`: `IsStandardType`, `TryGetBitLength`, `IsSigned`, `IsUnsigned`, `GetName`. See [[API Reference|API-Reference#data-type-metadata-canopendatatype-v1130]].

**`CanOpenFileOptions`**
Shared read options for format entry points. Exposes `MaxInputSize` (default 10 MiB) to limit parser input and reduce denial-of-service risk from unexpectedly large payloads, and `StrictParsing` (v1.12.0, default off) to fail fast with `EdsParseException` on tokens the lenient parser would silently coerce.

**`CanOpenWriteOptions`**
Optional write behavior for format entry point write methods. Set `ValidateBeforeWrite = true` (via `CanOpenWriteOptions.Validated`) to run model validation and throw `ModelValidationException` before serializing.

---

## D

**DCF (Device Configuration File)**
A configured instance of an EDS file for a specific network node. Extends EDS with concrete `ParameterValue` entries and a `[DeviceCommissioning]` section containing node ID, baud rate, and node name.

**DEFSTRUCT**
An Object Dictionary object type (0x06) defining a structure type (can have sub-objects).

**DEFTYPE**
An Object Dictionary object type (0x05) defining a standard or vendor-specific data type.

**DOMAIN**
An Object Dictionary object type (0x02) for arbitrary-length binary data (e.g., firmware images).

**Dynamic Channels**
A mechanism per CiA 302-4 for programmable devices that can dynamically extend their Object Dictionary at runtime.

---

## E

**EDS (Electronic Data Sheet)**
A device description file in INI format that defines the communication capabilities and configurable parameters of a CANopen device. Serves as a template — it describes what the device can do, not how it is currently configured.

**`ConvertToDcf`**
The conversion operation on `CanOpenFile.Eds` that creates a `DeviceConfigurationFile` from an `ElectronicDataSheet`, assigning a node ID, baud rate, and evaluating `$NODEID` formulas. Replaces the legacy `EdsToDcf` facade method.

---

## I

**INI Format**
A simple text format with sections (`[SectionName]`) and key-value pairs (`Key=Value`). Comments start with `;`. EDS, DCF, and CPJ files all use this format.

---

## L

**LSS (Layer Setting Services)**
A CANopen service (CiA 305) for configuring node ID and baud rate over the CAN bus without physical DIP switches.

---

## M

**Manufacturer Objects**
Object Dictionary entries in the index range 0x2000–0x5FFF, defined by the device manufacturer (not standardized by CiA).

**Modular Device**
A CANopen device consisting of a bus coupler (providing the CANopen interface) and pluggable I/O modules. The EDS describes available module types; the DCF lists actually connected modules.

**`ModelValidationException`**
Exception thrown when a model fails validation before a write operation. Exposes an `Issues` collection of `ValidationIssue` entries with path-based diagnostics. Thrown by `CanOpenWriteOptions.Validated` and `CanOpenFile.EnsureValid`.

---

## N

**Network Topology**
A description of one CANopen network within a CPJ file, including network name, all participating nodes (1–127), and optional base path for EDS/DCF files.

**$NODEID Formula**
An expression in EDS/DCF files (e.g., `$NODEID+0x180`) evaluated relative to the device's actual node ID. Used to compute node-relative COB-IDs for PDOs and SDOs. EdsDcfNet evaluates these formulas during `Eds.ConvertToDcf` conversion.

**Node ID**
A unique address (1–127) of a CANopen device on the network. Node ID 0 is reserved; node IDs 128–255 are not valid in standard CANopen.

**NULL**
An Object Dictionary object type (0x00) indicating an object with no data fields.

**NuGet**
The package manager for .NET. EdsDcfNet is published as the `EdsDcfNet` NuGet package.

---

## O

**Object Dictionary (OD)**
The central data object directory of every CANopen device. Each entry is addressable by a 16-bit index (0x0000–0xFFFF) and an optional 8-bit sub-index (0x00–0xFF). In EdsDcfNet, OD values can be read and written as strings or as typed .NET values via each entry's CANopen `DataType` (see [[Object Dictionary|Object-Dictionary]]).

**ObjectType**
The type of an OD entry: VAR (0x07), ARRAY (0x08), RECORD (0x09), or others (NULL, DOMAIN, DEFTYPE, DEFSTRUCT).

---

## P

**Parse Diagnostics**
Lenient-mode repairs reported by the `Read*WithDiagnostics` methods (v1.13.0). Each `ParseDiagnostic` carries a stable `Code` (`ParseDiagnosticCodes`), `Severity`, `Path`, `Line`, the offending `RawValue`, and the `CoercedTo` substitute. The same condition throws an `EdsParseException` with the same code under `StrictParsing`. See [[Error Handling|Error-Handling#parse-diagnostics-v1130]].

**PDO (Process Data Object)**
A CANopen message type for real-time exchange of process data (e.g., I/O values). PDOs are pre-configured for fast, producer-consumer style communication.

**RPDO (Receive PDO)**
A PDO that the device receives (input data).

**TPDO (Transmit PDO)**
A PDO that the device sends (output data).

---

## R

**RECORD**
An Object Dictionary object type (0x09) containing heterogeneous sub-objects (different data types). Sub-index 0 holds the sub-count; sub-indexes 1–N hold the fields.

**Round-Trip Fidelity**
The property that a file does not lose any information when read and written back unchanged. EdsDcfNet achieves this by preserving unknown sections in `AdditionalSections`.

---

## S

**SDO (Service Data Object)**
A CANopen access mechanism to the Object Dictionary of a device, used for configuration and diagnostics. SDOs are reliable (confirmed) but slower than PDOs.

**Semantic Versioning (SemVer)**
Versioning scheme `MAJOR.MINOR.PATCH` communicating the nature of changes. EdsDcfNet uses semantic-release to automate version bumps from commit messages.

**Source Link**
A technology that links the debugger directly to source code on GitHub, enabling step-through debugging of the EdsDcfNet source without downloading it manually.

**SRDO (Safety-Relevant Data Object)**
A safety-relevant data object per EN 50325-5 (CANopen Safety), used in safety-critical applications.

**StrictParsing**
Opt-in read option on `CanOpenFileOptions` (v1.12.0). When `true`, silent lenient-mode coercions (duplicate INI keys, unknown boolean/access-type/baud-rate tokens, malformed version and numeric attributes) throw an `EdsParseException` instead of mapping to defaults. Default remains lenient.

**Strong Naming**
Signing an assembly with a public/private key pair to give it a unique identity. `EdsDcfNet.dll` is strong-named as of v1.13.0; the key is committed and public (identity only, not authenticity). .NET Framework consumers must rebuild against 1.13.0.

---

## V

**VAR**
An Object Dictionary object type (0x07) for a single variable (no sub-objects).

**VendorNumber**
A unique manufacturer identifier assigned by CiA to vendors. Used in the `[DeviceInfo]` section and in the Identity Object (0x1018, sub-index 1).

---

## X

**XDC (XML Device Configuration)**
A CiA 311 XML file that is the configured instance of an XDD for a specific network node. Contains an object dictionary with actual parameter values, commissioning data (node ID, baud rate), and an optional `ApplicationProcess` element. The XML equivalent of DCF.

**XDD (XML Device Description)**
A CiA 311 XML file describing a CANopen device's communication capabilities and configurable parameters. The XML equivalent of EDS. May contain an `ApplicationProcess` element (§6.4.5) for application-level parameter description.

---

## See Also

- [[Architecture|Architecture]]
- [[API Reference|API-Reference]]
- [[Reading and Writing XDD/XDC Files|Reading-and-Writing-XDD-XDC-Files]]
- [CiA DS 306 Specification](https://www.can-cia.org/) (CiA member access)
