



**namespace**:  `RageLib.Resources`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - `RAGE_Vector4`
#### Syntax

```csharp
public class RAGE_Vector4 : ResourceSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| method | ` RAGE_Vector4 ()` | __
| method | ` RAGE_Vector4 (float x1, float x2, float x3, float x4)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Length` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `static operator RAGE_Vector4(Vector4 v)` | __ |
| method | `static operator Vector4(RAGE_Vector4 v)` | __ |
| method | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| method | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
