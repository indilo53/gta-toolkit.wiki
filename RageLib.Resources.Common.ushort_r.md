Represents a ushort that can be referenced in a resource structure. 




**namespace**:  `RageLib.Resources.Common`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - `ushort_r`
#### Syntax

```csharp
public class ushort_r : ResourceSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Length` | _Gets the length of the ushort._ |
| [[/images/property.jpg]] | `Value` | _Gets or sets the ushort value._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `static operator ushort(ushort_r value)` | __ |
| [[/images/method.jpg]] | `static operator ushort_r(ushort value)` | __ |
| [[/images/method.jpg]] | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data block._ |
| [[/images/method.jpg]] | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data block._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
