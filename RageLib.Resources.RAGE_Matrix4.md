



**namespace**:  `RageLib.Resources`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - `RAGE_Matrix4`
#### Syntax

```csharp
public class RAGE_Matrix4 : ResourceSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| method | ` RAGE_Matrix4 ()` | __
| method | ` RAGE_Matrix4 (float m11, float m12, float m13, float m14, float m21, float m22, float m23, float m24, float m31, float m32, float m33, float m34, float m41, float m42, float m43, float m44)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Length` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| method | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
