Represents a wrapper for a binary file in an RPFv7 archive. 




**namespace**:  `RageLib.GTA5.ArchiveWrappers`


#### Inheritance Hierarchy

- [`IArchiveFile`](RageLib.Archives.IArchiveFile)
  - [`IArchiveBinaryFile`](RageLib.Archives.IArchiveBinaryFile)
    - `RageArchiveBinaryFileWrapper7`
#### Syntax

```csharp
public class RageArchiveBinaryFileWrapper7 : IArchiveBinaryFile
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CompressedSize` | _Gets the compressed size of the file._ |
| [[/images/property.jpg]] | `IsCompressed` | _Gets or sets a value indicating whether the file is compressed._ |
| [[/images/property.jpg]] | `IsEncrypted` | _Gets or sets a value indicating whether the file is encrypted._ |
| [[/images/property.jpg]] | `Name` | _Gets or sets the name of the file._ |
| [[/images/property.jpg]] | `Size` | __ |
| [[/images/property.jpg]] | `UncompressedSize` | _Gets or sets a value indicating the uncompressed size of the file. This property can only be set if the file is compressed._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Export(string fileName)` | _Exports a binary file._ |
| [[/images/method.jpg]] | `void Export(Stream stream)` | _Exports a binary file._ |
| [[/images/method.jpg]] | `Stream GetStream()` | _Gets the stream that respresents the possibly compressed content of the file._ |
| [[/images/method.jpg]] | `void Import(string fileName)` | _Imports a binary file._ |
| [[/images/method.jpg]] | `void Import(Stream stream)` | _Imports a binary file._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
