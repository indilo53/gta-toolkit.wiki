Represents a data writer. 




**namespace**:  `RageLib.Data`


#### Inheritance Hierarchy

- `DataWriter`
  - [`MetaDataWriter`](RageLib.GTA5.ResourceWrappers.PC.Meta.Data.MetaDataWriter)
  - [`ResourceDataWriter`](RageLib.Resources.ResourceDataWriter)
#### Syntax

```csharp
public class DataWriter
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| method | ` DataWriter (Stream stream, Endianess endianess=Endianess.LittleEndian)` | _Initializes a new data writer for the specified stream._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Endianess` | _Gets or sets the endianess of the underlying stream._ |
| property | `Length` | _Gets the length of the underlying stream._ |
| property | `Position` | _Gets or sets the position within the underlying stream._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `void Write(byte value)` | _Writes a byte._ |
| method | `void Write(byte[] value)` | _Writes a sequence of bytes._ |
| method | `void Write(short value)` | _Writes a signed 16-bit value._ |
| method | `void Write(int value)` | _Writes a signed 32-bit value._ |
| method | `void Write(long value)` | _Writes a signed 64-bit value._ |
| method | `void Write(ushort value)` | _Writes an unsigned 16-bit value._ |
| method | `void Write(uint value)` | _Writes an unsigned 32-bit value._ |
| method | `void Write(ulong value)` | _Writes an unsigned 64-bit value._ |
| method | `void Write(float value)` | _Writes a single precision floating point value._ |
| method | `void Write(double value)` | _Writes a double precision floating point value._ |
| method | `void Write(string value)` | _Writes a string._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
