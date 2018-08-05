Represents a resource data writer. 




**namespace**:  `RageLib.Resources`


#### Inheritance Hierarchy

- [`DataWriter`](RageLib.Data.DataWriter)
  - `ResourceDataWriter`
#### Syntax

```csharp
public class ResourceDataWriter : DataWriter
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ResourceDataWriter (Stream systemStream, Stream graphicsStream, Endianess endianess=Endianess.LittleEndian)` | _Initializes a new resource data reader for the specified system- and graphics-stream._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Length` | _Gets the length of the underlying stream._ |
| [[/images/property.jpg]] | `Position` | _Gets or sets the position within the underlying stream._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void WriteBlock(IResourceBlock value)` | _Writes a block._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
