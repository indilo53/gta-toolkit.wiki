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
| [[/images/method.jpg]] | ` DataReader (Stream stream, Endianess endianess=Endianess.LittleEndian)` | _Initializes a new data reader for the specified stream._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Endianess` | _Gets or sets the endianess of the underlying stream._ |
| [[/images/property.jpg]] | `Length` | _Gets the length of the underlying stream._ |
| [[/images/property.jpg]] | `Position` | _Gets or sets the position within the underlying stream._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `byte ReadByte()` | _Reads a byte._ |
| [[/images/method.jpg]] | `[] ReadBytes(int count)` | _Reads a sequence of bytes._ |
| [[/images/method.jpg]] | `double ReadDouble()` | _Reads a double precision floating point value._ |
| [[/images/method.jpg]] | `short ReadInt16()` | _Reads a signed 16-bit value._ |
| [[/images/method.jpg]] | `int ReadInt32()` | _Reads a signed 32-bit value._ |
| [[/images/method.jpg]] | `long ReadInt64()` | _Reads a signed 64-bit value._ |
| [[/images/method.jpg]] | `float ReadSingle()` | _Reads a single precision floating point value._ |
| [[/images/method.jpg]] | `string ReadString()` | _Reads a string._ |
| [[/images/method.jpg]] | `ushort ReadUInt16()` | _Reads an unsigned 16-bit value._ |
| [[/images/method.jpg]] | `uint ReadUInt32()` | _Reads an unsigned 32-bit value._ |
| [[/images/method.jpg]] | `ulong ReadUInt64()` | _Reads an unsigned 64-bit value._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
