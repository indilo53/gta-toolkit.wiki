Represents a part of a stream. 




**namespace**:  `RageLib.Data`


#### Inheritance Hierarchy

- `Stream`
  - `PartialStream`
#### Syntax

```csharp
public class PartialStream
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` PartialStream (Stream baseStream, GetOffsetDelegate getOffsetDelegate, GetLengthDelegate getLengthDelegate, SetLengthDelegate setLengthDelegate=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CanRead` | _Gets a value indicating whether the stream supports reading._ |
| [[/images/property.jpg]] | `CanSeek` | _Gets a value indicating whether the stream supports seeking._ |
| [[/images/property.jpg]] | `CanWrite` | _Gets a value indicating whether the stream supports writing._ |
| [[/images/property.jpg]] | `Length` | _Gets the length of the stream._ |
| [[/images/property.jpg]] | `Position` | _Gets or sets the position within the stream._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Flush()` | _Clears all buffers for the stream._ |
| [[/images/method.jpg]] | `int Read(byte[] buffer, int offset, int count)` | _Reads a sequence of bytes from the stream._ |
| [[/images/method.jpg]] | `long Seek(long offset, SeekOrigin origin)` | _Sets the position within the stream._ |
| [[/images/method.jpg]] | `void SetLength(long value)` | _Sets the length of the stream._ |
| [[/images/method.jpg]] | `void Write(byte[] buffer, int offset, int count)` | _Writes a sequence of bytes to the stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
