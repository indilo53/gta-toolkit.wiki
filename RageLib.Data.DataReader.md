Represents a data reader. 




**namespace**:  `RageLib.Data`


#### Inheritance Hierarchy

- `DataReader`
  - [`PsoDataReader`](RageLib.GTA5.PSOWrappers.Data.PsoDataReader)
  - [`MetaDataReader`](RageLib.GTA5.ResourceWrappers.PC.Meta.Data.MetaDataReader)
  - [`ResourceDataReader`](RageLib.Resources.ResourceDataReader)
#### Syntax

```csharp
public class DataReader
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| method | ` DataReader (Stream stream, Endianess endianess=Endianess.LittleEndian)` | _Initializes a new data reader for the specified stream._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Endianess` | _Gets or sets the endianess of the underlying stream._ |
| property | `Length` | _Gets the length of the underlying stream._ |
| property | `Position` | _Gets or sets the position within the underlying stream._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `byte ReadByte()` | _Reads a byte._ |
| method | `[] ReadBytes(int count)` | _Reads a sequence of bytes._ |
| method | `double ReadDouble()` | _Reads a double precision floating point value._ |
| method | `short ReadInt16()` | _Reads a signed 16-bit value._ |
| method | `int ReadInt32()` | _Reads a signed 32-bit value._ |
| method | `long ReadInt64()` | _Reads a signed 64-bit value._ |
| method | `float ReadSingle()` | _Reads a single precision floating point value._ |
| method | `string ReadString()` | _Reads a string._ |
| method | `ushort ReadUInt16()` | _Reads an unsigned 16-bit value._ |
| method | `uint ReadUInt32()` | _Reads an unsigned 32-bit value._ |
| method | `ulong ReadUInt64()` | _Reads an unsigned 64-bit value._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
