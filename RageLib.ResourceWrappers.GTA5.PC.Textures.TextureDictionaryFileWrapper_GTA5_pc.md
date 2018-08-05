Represents a wrapper for a GTA5PC texture dictionary file. 




**namespace**:  `RageLib.ResourceWrappers.GTA5.PC.Textures`


#### Inheritance Hierarchy

- [`IResourceFile`](RageLib.ResourceWrappers.IResourceFile)
  - [`ITextureDictionaryFile`](RageLib.ResourceWrappers.ITextureDictionaryFile)
    - `TextureDictionaryFileWrapper_GTA5_pc`
#### Syntax

```csharp
public class TextureDictionaryFileWrapper_GTA5_pc : ITextureDictionaryFile
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TextureDictionaryFileWrapper_GTA5_pc ()` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `TextureDictionary` | _Gets the texture dictionary._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Load(string fileName)` | _Loads the texture dictionary from a file._ |
| [[/images/method.jpg]] | `void Load(Stream stream)` | _Loads the resource from a stream._ |
| [[/images/method.jpg]] | `void Save(string fileName)` | _Saves the texture dictionary to a file._ |
| [[/images/method.jpg]] | `void Save(Stream stream)` | _Saves the resource to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
