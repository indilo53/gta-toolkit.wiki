Represents a directory in an RPFv7 archive. 




**namespace**:  `RageLib.GTA5.Archives`


#### Inheritance Hierarchy

- [`IRageArchiveEntry7`](RageLib.GTA5.Archives.IRageArchiveEntry7)
  - `RageArchiveDirectory7`
#### Syntax

```csharp
public class RageArchiveDirectory7 : IRageArchiveEntry7
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `EntriesCount` | __ |
| [[/images/property.jpg]] | `EntriesIndex` | __ |
| [[/images/property.jpg]] | `Name` | __ |
| [[/images/property.jpg]] | `NameOffset` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Read(DataReader reader)` | _Reads the directory entry._ |
| [[/images/method.jpg]] | `void Write(DataWriter writer)` | _Writes the directory entry._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
