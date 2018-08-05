



**namespace**:  `RageLib.Resources.GTA5.PC.Meta`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - [`FileBase64_GTA5_pc`](RageLib.Resources.FileBase64_GTA5_pc)
        - `MetaFile`
#### Syntax

```csharp
public class MetaFile : FileBase64_GTA5_pc
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `DataBlocksCount` | __ |
| [[/images/property.jpg]] | `DataBlocksPointer` | __ |
| [[/images/property.jpg]] | `EnumInfosCount` | __ |
| [[/images/property.jpg]] | `EnumInfosPointer` | __ |
| [[/images/property.jpg]] | `HasUselessData` | __ |
| [[/images/property.jpg]] | `NamePointer` | __ |
| [[/images/property.jpg]] | `RootBlockIndex` | __ |
| [[/images/property.jpg]] | `StructureInfosCount` | __ |
| [[/images/property.jpg]] | `StructureInfosPointer` | __ |
| [[/images/property.jpg]] | `Unknown_10h` | __ |
| [[/images/property.jpg]] | `Unknown_14h` | __ |
| [[/images/property.jpg]] | `Unknown_17h` | __ |
| [[/images/property.jpg]] | `Unknown_18h` | __ |
| [[/images/property.jpg]] | `Unknown_4Eh` | __ |
| [[/images/property.jpg]] | `Unknown_50h` | __ |
| [[/images/property.jpg]] | `Unknown_54h` | __ |
| [[/images/property.jpg]] | `Unknown_58h` | __ |
| [[/images/property.jpg]] | `Unknown_5Ch` | __ |
| [[/images/property.jpg]] | `Unknown_60h` | __ |
| [[/images/property.jpg]] | `Unknown_64h` | __ |
| [[/images/property.jpg]] | `Unknown_68h` | __ |
| [[/images/property.jpg]] | `Unknown_6Ch` | __ |
| [[/images/property.jpg]] | `UselessPointer` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `[] GetReferences()` | _Returns a list of data blocks which are referenced by this block._ |
| [[/images/method.jpg]] | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| [[/images/method.jpg]] | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
