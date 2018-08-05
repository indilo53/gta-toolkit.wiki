Represents an array of pointers where each points to an object of type T. 




**namespace**:  `RageLib.Resources.Common`


#### Inheritance Hierarchy

- [`IResourceBlock`](RageLib.Resources.IResourceBlock)
  - [`IResourceSystemBlock`](RageLib.Resources.IResourceSystemBlock)
    - [`ResourceSystemBlock`](RageLib.Resources.ResourceSystemBlock)
      - `ResourcePointerArray64`
#### Syntax

```csharp
public class ResourcePointerArray64 : ResourceSystemBlock
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ResourcePointerArray64 ()` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Count` | __ |
| [[/images/property.jpg]] | `IsReadOnly` | __ |
| [[/images/property.jpg]] | `Length` | __ |
| [[/images/property.jpg]] | `this[int index]` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Add(T item)` | __ |
| [[/images/method.jpg]] | `void Clear()` | __ |
| [[/images/method.jpg]] | `bool Contains(T item)` | __ |
| [[/images/method.jpg]] | `void CopyTo(T[] array, int arrayIndex)` | __ |
| [[/images/method.jpg]] | `> GetEnumerator()` | __ |
| [[/images/method.jpg]] | `int GetNonEmptyNumber()` | __ |
| [[/images/method.jpg]] | `[] GetReferences()` | _Returns a list of data blocks that are referenced by this block._ |
| [[/images/method.jpg]] | `int IndexOf(T item)` | __ |
| [[/images/method.jpg]] | `void Insert(int index, T item)` | __ |
| [[/images/method.jpg]] | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data block._ |
| [[/images/method.jpg]] | `bool Remove(T item)` | __ |
| [[/images/method.jpg]] | `void RemoveAt(int index)` | __ |
| [[/images/method.jpg]] | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data block._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
