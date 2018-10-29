



**namespace**:  `RageLib.Resources.GTA5.PC.Meta`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - `EnumInfo`
#### Syntax

```csharp
public class EnumInfo : ResourceSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| method | ` EnumInfo ()` | __
| method | ` EnumInfo (int enumNameHash, int enumKey, long entriesPointer, int Unkown_14h, ResourceSimpleArray< EnumEntryInfo > entries)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `EntriesCount` | __ |
| property | `EntriesPointer` | __ |
| property | `EnumKey` | __ |
| property | `EnumNameHash` | __ |
| property | `Unknown_14h` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `[] GetReferences()` | _Returns a list of data blocks which are referenced by this block._ |
| method | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| method | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
