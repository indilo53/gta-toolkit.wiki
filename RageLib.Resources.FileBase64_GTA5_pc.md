



**namespace**:  `RageLib.Resources`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - `FileBase64_GTA5_pc`
        - [`FilterDictionary`](RageLib.Resources.FilterDictionary)
        - [`Bound`](RageLib.Resources.GTA5.PC.Bounds.Bound)
        - [`BoundDictionary`](RageLib.Resources.GTA5.PC.Bounds.BoundDictionary)
        - [`ClipDictionary`](RageLib.Resources.GTA5.PC.Clips.ClipDictionary)
        - [`ClothDictionary`](RageLib.Resources.GTA5.PC.Clothes.ClothDictionary)
        - [`Drawable`](RageLib.Resources.GTA5.PC.Drawables.Drawable)
        - [`DrawableDictionary`](RageLib.Resources.GTA5.PC.Drawables.DrawableDictionary)
        - [`GtaDrawableDictionary`](RageLib.Resources.GTA5.PC.Drawables.GtaDrawableDictionary)
        - [`ExpressionDictionary`](RageLib.Resources.GTA5.PC.Expressions.ExpressionDictionary)
        - [`FragType`](RageLib.Resources.GTA5.PC.Fragments.FragType)
        - [`MetaFile`](RageLib.Resources.GTA5.PC.Meta.MetaFile)
        - [`Navigation`](RageLib.Resources.GTA5.PC.Navigations.Navigation)
        - [`NodesFile`](RageLib.Resources.GTA5.PC.Nodes.NodesFile)
        - [`ParticleEffectsList`](RageLib.Resources.GTA5.PC.Particles.ParticleEffectsList)
        - [`TextureDictionary`](RageLib.Resources.GTA5.PC.Textures.TextureDictionary)
        - [`VehicleRecords`](RageLib.Resources.GTA5.PC.VehicleRecords.VehicleRecords)
        - [`WaypointRecord`](RageLib.Resources.GTA5.PC.WaypointRecords.WaypointRecord)
#### Syntax

```csharp
public class FileBase64_GTA5_pc : ResourceSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Length` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `[] GetReferences()` | _Returns a list of data blocks which are referenced by this block._ |
| [[/images/method.jpg]] | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data-block from a stream._ |
| [[/images/method.jpg]] | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data-block to a stream._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
