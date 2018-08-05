



**namespace**:  `RageLib.Resources.GTA5.PC.Particles`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - `Domain`
        - [`DomainAttractor`](RageLib.Resources.GTA5.PC.Particles.DomainAttractor)
        - [`DomainBox`](RageLib.Resources.GTA5.PC.Particles.DomainBox)
        - [`DomainCylinder`](RageLib.Resources.GTA5.PC.Particles.DomainCylinder)
        - [`DomainSphere`](RageLib.Resources.GTA5.PC.Particles.DomainSphere)
#### Syntax

```csharp
public class Domain : ResourceSystemBlock, IResourceXXSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `[] GetParts()` | _Returns a list of data blocks that are part of this block._ |
| [[/images/method.jpg]] | `IResourceSystemBlock GetType(ResourceDataReader reader, params object[] parameters)` | __ |
| [[/images/method.jpg]] | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| [[/images/method.jpg]] | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
