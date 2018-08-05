Represents an RPFv7 archive. 




**namespace**:  `RageLib.GTA5.Archives`


#### Inheritance Hierarchy

- `IDisposable`
  - `RageArchive7`
#### Syntax

```csharp
public class RageArchive7
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| method | ` RageArchive7 (Stream fileStream, bool leaveOpen=false)` | _Creates an RPFv7 archive._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `BaseStream` | __ |
| property | `Encryption` | __ |
| property | `Root` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Dispose()` | _Releases all resources used by the archive._ |
| [[/images/method.jpg]] | `void ReadHeader(byte[] aesKey=null, byte[] ngKey=null)` | _Reads the archive header._ |
| [[/images/method.jpg]] | `void WriteHeader(byte[] aesKey=null, byte[] ngKey=null)` | _Writes the archive header._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
