



**namespace**:  `RageLib.GTA5.ResourceWrappers.PC`


#### Inheritance Hierarchy

- `MetaXmlBase`
  - [`MetaXml`](RageLib.GTA5.ResourceWrappers.PC.Meta.MetaXml)
  - [`PsoXml`](RageLib.GTA5.ResourceWrappers.PC.PSO.PsoXml)
  - [`RbfXml`](RageLib.GTA5.ResourceWrappers.PC.RBF.RbfXml)
#### Syntax

```csharp
public class MetaXmlBase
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
| method | `void CloseTag(StringBuilder sb, int indent, string name, bool appendLine=true)` | __ |
| method | `void ErrorXml(StringBuilder sb, int indent, string msg)` | __ |
| method | `string FormatHash(MetaName h)` | __ |
| method | `string FormatHashSwap(MetaName h)` | __ |
| method | `string FormatVector2(Vector2 v)` | __ |
| method | `string FormatVector2Swap(Vector2 v)` | __ |
| method | `string FormatVector3(Vector3 v)` | __ |
| method | `string FormatVector3Swap(Vector3 v)` | __ |
| method | `string FormatVector4(Vector3 v)` | __ |
| method | `string FormatVector4(Vector4 v)` | __ |
| method | `string FormatVector4Swap(Vector4 v)` | __ |
| method | `string FormatVector4SwapXYZOnly(Vector4 v)` | __ |
| method | `string HashString(MetaName h)` | __ |
| method | `void Indent(StringBuilder sb, int indent)` | __ |
| method | `void OneLineTag(StringBuilder sb, int indent, string name, string text)` | __ |
| method | `void OpenTag(StringBuilder sb, int indent, string name, bool appendLine=true)` | __ |
| method | `void SelfClosingTag(StringBuilder sb, int indent, string val)` | __ |
| method | `void StringTag(StringBuilder sb, int indent, string name, string text)` | __ |
| method | `string UintString(uint h)` | __ |
| method | `void ValueTag(StringBuilder sb, int indent, string name, string val)` | __ |
| method | `void WriteItemArray< T >(StringBuilder sb, T[] arr, int ind, string name, string typeName, Func< T, string > formatter)` | __ |
| method | `void WriteRawArray< T >(StringBuilder sb, T[] arr, int ind, string name, string typeName, Func< T, string > formatter=null, int arrRowSize=10)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
