Represents a wrapper for a directory in an RPFv7 archive. 




**namespace**:  `RageLib.GTA5.ArchiveWrappers`


#### Inheritance Hierarchy

- [`IArchiveDirectory`](RageLib.Archives.IArchiveDirectory)
  - `RageArchiveDirectoryWrapper7`
#### Syntax

```csharp
public class RageArchiveDirectoryWrapper7 : IArchiveDirectory
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Name` | _Gets or sets the name of the directory._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `IArchiveBinaryFile CreateBinaryFile()` | _Creates a new binary file inside this directory._ |
| method | `IArchiveDirectory CreateDirectory()` | _Creates a new directory inside this directory._ |
| method | `IArchiveResourceFile CreateResourceFile()` | _Creates a new resource file inside this directory._ |
| method | `void DeleteDirectory(IArchiveDirectory directory)` | _Deletes an existing directory inside this directory._ |
| method | `void DeleteFile(IArchiveFile file)` | _Deletes an existing file inside this directory._ |
| method | `void Dispose()` | __ |
| method | `[] GetDirectories()` | _Returns a directory list from the current directory._ |
| method | `IArchiveDirectory GetDirectory(string name)` | _Returns a directory from the current directory._ |
| method | `IArchiveFile GetFile(string name)` | _Returns a file from the current directory._ |
| method | `[] GetFiles()` | _Returns a file list from the current directory._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
