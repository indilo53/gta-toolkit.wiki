Represents a data block of the graphics segmenet in a resource file. 




**namespace**:  `RageLib.Resources`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceGraphicsBlock`](RageLib.Resources.IResourceGraphicsBlock)
    - `ResourceGraphicsBlock`
      - [`TextureData_GTA5_pc`](RageLib.Resources.GTA5.PC.Textures.TextureData_GTA5_pc)
#### Syntax

```csharp
public class ResourceGraphicsBlock : IResourceGraphicsBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Length` | _Gets the length of the data block._ |
| [[/images/property.jpg]] | `Position` | _Gets or sets the position of the data block._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data block._ |
| [[/images/method.jpg]] | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data block._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
