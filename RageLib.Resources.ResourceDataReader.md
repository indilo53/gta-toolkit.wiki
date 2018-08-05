Represents a resource data reader. 




**namespace**:  `RageLib.Resources`


#### Inheritance Hierarchy

- [`DataReader`](RageLib.Data.DataReader)
  - `ResourceDataReader`
#### Syntax

```csharp
public class ResourceDataReader : DataReader
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ResourceDataReader (Stream systemStream, Stream graphicsStream, Endianess endianess=Endianess.LittleEndian)` | _Initializes a new resource data reader for the specified system- and graphics-stream._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Length` | _Gets the length of the underlying stream._ |
| [[/images/property.jpg]] | `Position` | _Gets or sets the position within the underlying stream._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `T ReadBlock< T >(params object[] parameters)` | _Reads a block._ |
| [[/images/method.jpg]] | `T ReadBlockAt< T >(ulong position, params object[] parameters)` | _Reads a block at a specified position._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
