Represents a wrapper for an RPFv7 archive. 




**namespace**:  `RageLib.GTA5.ArchiveWrappers`


#### Inheritance Hierarchy

- `IDisposable`
  - [`IArchive`](RageLib.Archives.IArchive)
    - `RageArchiveWrapper7`
#### Syntax

```csharp
public class RageArchiveWrapper7 : IArchive
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `FileName` | __ |
| property | `Root` | _Gets the root directory of the archive._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `RageArchiveWrapper7 Create(string fileName)` | __ |
| method | `RageArchiveWrapper7 Create(Stream stream, string fileName, bool leaveOpen=false)` | __ |
| method | `void Dispose()` | _Releases all resources used by the archive._ |
| method | `void Flush()` | _Clears all buffers for this archive and causes any buffered data to be written to the underlying device._ |
| method | `RageArchiveWrapper7 Open(string fileName)` | __ |
| method | `RageArchiveWrapper7 Open(Stream stream, string fileName, bool leaveOpen=false)` | __ |
| method | `void RequestBytes(RageArchiveBinaryFile7 file_, long newLength)` | __ |
| method | `void RequestBytesRES(RageArchiveResourceFile7 file_, long newLength)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
