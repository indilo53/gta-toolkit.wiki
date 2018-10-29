



**namespace**:  `RageLib.Resources.GTA5.PC.Bounds`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - [`FileBase64_GTA5_pc`](RageLib.Resources.FileBase64_GTA5_pc)
        - `Bound`
          - [`BoundBox`](RageLib.Resources.GTA5.PC.Bounds.BoundBox)
          - [`BoundCapsule`](RageLib.Resources.GTA5.PC.Bounds.BoundCapsule)
          - [`BoundComposite`](RageLib.Resources.GTA5.PC.Bounds.BoundComposite)
          - [`BoundCylinder`](RageLib.Resources.GTA5.PC.Bounds.BoundCylinder)
          - [`BoundDisc`](RageLib.Resources.GTA5.PC.Bounds.BoundDisc)
          - [`BoundGeometry`](RageLib.Resources.GTA5.PC.Bounds.BoundGeometry)
          - [`BoundPlane`](RageLib.Resources.GTA5.PC.Bounds.BoundPlane)
          - [`BoundSphere`](RageLib.Resources.GTA5.PC.Bounds.BoundSphere)
#### Syntax

```csharp
public class Bound : FileBase64_GTA5_pc, IResourceXXSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `PedDensity` | __ |
| property | `RoomId` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `IResourceSystemBlock GetType(ResourceDataReader reader, params object[] parameters)` | __ |
| method | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| method | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
