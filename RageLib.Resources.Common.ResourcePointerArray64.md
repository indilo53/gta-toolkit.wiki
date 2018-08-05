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
| method | ` ResourcePointerArray64 ()` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Count` | __ |
| property | `IsReadOnly` | __ |
| property | `Length` | __ |
| property | `this[int index]` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `void Add(T item)` | __ |
| method | `void Clear()` | __ |
| method | `bool Contains(T item)` | __ |
| method | `void CopyTo(T[] array, int arrayIndex)` | __ |
| method | `> GetEnumerator()` | __ |
| method | `int GetNonEmptyNumber()` | __ |
| method | `[] GetReferences()` | _Returns a list of data blocks that are referenced by this block._ |
| method | `int IndexOf(T item)` | __ |
| method | `void Insert(int index, T item)` | __ |
| method | `void Read(ResourceDataReader reader, params object[] parameters)` | _Reads the data block._ |
| method | `bool Remove(T item)` | __ |
| method | `void RemoveAt(int index)` | __ |
| method | `void Write(ResourceDataWriter writer, params object[] parameters)` | _Writes the data block._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
