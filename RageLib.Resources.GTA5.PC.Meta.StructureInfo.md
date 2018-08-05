



**namespace**:  `RageLib.Resources.GTA5.PC.Meta`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - `StructureInfo`
#### Syntax

```csharp
public class StructureInfo : ResourceSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `EntriesCount` | __ |
| [[/images/property.jpg]] | `EntriesPointer` | __ |
| [[/images/property.jpg]] | `StructureKey` | __ |
| [[/images/property.jpg]] | `StructureLength` | __ |
| [[/images/property.jpg]] | `StructureNameHash` | __ |
| [[/images/property.jpg]] | `Unknown_1Ch` | __ |
| [[/images/property.jpg]] | `Unknown_8h` | __ |
| [[/images/property.jpg]] | `Unknown_Ch` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `[] GetReferences()` | _Returns a list of data blocks which are referenced by this block._ |
| [[/images/method.jpg]] | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| [[/images/method.jpg]] | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
