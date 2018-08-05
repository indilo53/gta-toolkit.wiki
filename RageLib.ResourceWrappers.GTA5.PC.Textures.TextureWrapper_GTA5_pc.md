Represents a wrapper for a GTA5PC texture. 




**namespace**:  `RageLib.ResourceWrappers.GTA5.PC.Textures`


#### Inheritance Hierarchy

- [`ITexture`](RageLib.ResourceWrappers.ITexture)
  - `TextureWrapper_GTA5_pc`
#### Syntax

```csharp
public class TextureWrapper_GTA5_pc : ITexture
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| method | ` TextureWrapper_GTA5_pc ()` | __
| method | ` TextureWrapper_GTA5_pc (TextureDX11 texture)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Format` | __ |
| property | `Height` | __ |
| property | `Levels` | __ |
| property | `MipMapLevels` | __ |
| property | `Name` | __ |
| property | `Stride` | __ |
| property | `Width` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Encode(byte[] data, TextureFormat format)` | __ |
| [[/images/method.jpg]] | `[] GetTextureData(int mipMapLevel)` | _Gets the texture data of the specified mipMapLevel._ |
| [[/images/method.jpg]] | `[] GetTextureData()` | _Gets the texture data._ |
| [[/images/method.jpg]] | `void Reset(int width, int height, int mipMapLevels, int stride, TextureFormat format)` | _Resets all the data of the texture._ |
| [[/images/method.jpg]] | `void SetTextureData(byte[] data, int mipMapLevel)` | _Sets the texture data of the specified mipMapLevel._ |
| [[/images/method.jpg]] | `void SetTextureData(byte[] data)` | _Sets the texture data._ |
| [[/images/method.jpg]] | `void UpdateClass()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
