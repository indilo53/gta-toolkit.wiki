Represents a resource file in an RPFv7 archive. 




**namespace**:  `RageLib.GTA5.Archives`


#### Inheritance Hierarchy

- [`IRageArchiveEntry7`](RageLib.GTA5.Archives.IRageArchiveEntry7)
  - [`IRageArchiveFileEntry7`](RageLib.GTA5.Archives.IRageArchiveFileEntry7)
    - `RageArchiveResourceFile7`
#### Syntax

```csharp
public class RageArchiveResourceFile7 : IRageArchiveFileEntry7
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `FileOffset` | __ |
| [[/images/property.jpg]] | `FileSize` | __ |
| [[/images/property.jpg]] | `GraphicsFlags` | __ |
| [[/images/property.jpg]] | `Name` | __ |
| [[/images/property.jpg]] | `NameOffset` | __ |
| [[/images/property.jpg]] | `SystemFlags` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Read(DataReader reader)` | _Reads the resource file entry._ |
| [[/images/method.jpg]] | `void Write(DataWriter writer)` | _Writes the resource file entry._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
