Represents an array of type T. 




**namespace**:  `RageLib.Resources.Common`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - [`ListBase< T >`](RageLib.Resources.Common.ListBase)
        - `ResourceSimpleArray`
#### Syntax

```csharp
public class ResourceSimpleArray
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ResourceSimpleArray ()` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Length` | _Gets the length of the data block._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `[] GetParts()` | _Returns a list of data blocks that are part of this block._ |
| [[/images/method.jpg]] | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data block._ |
| [[/images/method.jpg]] | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data block._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
