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
| [[/images/property.jpg]] | `Key` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `[] Decrypt(byte[] data)` | _Decrypts data._ |
| [[/images/method.jpg]] | `[] Decrypt(byte[] data, byte[] key)` | _Decrypts data._ |
| [[/images/method.jpg]] | `[] DecryptBlock(byte[] data, uint[] key)` | __ |
| [[/images/method.jpg]] | `[] DecryptRoundA(byte[] data, uint[] key, uint[][] table)` | __ |
| [[/images/method.jpg]] | `[] DecryptRoundB(byte[] data, uint[] key, uint[][] table)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
