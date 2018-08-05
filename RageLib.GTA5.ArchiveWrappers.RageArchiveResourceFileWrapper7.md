Represents a wrapper for a resource file in an RPFv7 archive. 




**namespace**:  `RageLib.GTA5.ArchiveWrappers`


#### Inheritance Hierarchy

- [`IArchiveFile`](RageLib.Archives.IArchiveFile)
  - [`IArchiveResourceFile`](RageLib.Archives.IArchiveResourceFile)
    - `RageArchiveResourceFileWrapper7`
#### Syntax

```csharp
public class RageArchiveResourceFileWrapper7 : IArchiveResourceFile
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Name` | _Gets or sets the name of the file._ |
| [[/images/property.jpg]] | `Size` | _Gets the size of the file._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Export(string fileName)` | _Exports a resource file._ |
| [[/images/method.jpg]] | `void Export(Stream stream)` | _Exports a resource file._ |
| [[/images/method.jpg]] | `void Import(string fileName)` | _Imports a resource file._ |
| [[/images/method.jpg]] | `void Import(Stream stream)` | _Imports a resource file._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
