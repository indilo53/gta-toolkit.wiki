Represents a GTA5 encryption algorithm. 




**namespace**:  `RageLib.GTA5.Cryptography`


#### Inheritance Hierarchy

- [`IEncryptionAlgorithm`](RageLib.Cryptography.IEncryptionAlgorithm)
  - `GTA5Crypto`
#### Syntax

```csharp
public class GTA5Crypto : IEncryptionAlgorithm
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Key` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `[] Decrypt(byte[] data)` | _Decrypts data._ |
| method | `[] Decrypt(byte[] data, byte[] key)` | _Decrypts data._ |
| method | `[] DecryptBlock(byte[] data, uint[] key)` | __ |
| method | `[] DecryptRoundA(byte[] data, uint[] key, uint[][] table)` | __ |
| method | `[] DecryptRoundB(byte[] data, uint[] key, uint[][] table)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
