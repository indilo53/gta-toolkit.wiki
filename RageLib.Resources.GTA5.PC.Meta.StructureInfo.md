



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
| method | ` StructureInfo ()` | __
| method | ` StructureInfo (int structureNameHash, int structureKey, int unknown_8h, int unknown_Ch, long entriesPointer, int structureLength, short unknown_1Ch, ResourceSimpleArray< StructureEntryInfo > entries)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `EntriesCount` | __ |
| property | `EntriesPointer` | __ |
| property | `StructureKey` | __ |
| property | `StructureLength` | __ |
| property | `StructureNameHash` | __ |
| property | `Unknown_1Ch` | __ |
| property | `Unknown_8h` | __ |
| property | `Unknown_Ch` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `[] GetReferences()` | _Returns a list of data blocks which are referenced by this block._ |
| method | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| method | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
