Represents an AES encryption algorithm. 




**namespace**:  `RageLib.Cryptography`


#### Inheritance Hierarchy

- [`IEncryptionAlgorithm`](RageLib.Cryptography.IEncryptionAlgorithm)
  - `AesEncryption`
#### Syntax

```csharp
public class AesEncryption : IEncryptionAlgorithm
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` AesEncryption (byte[] key, int rounds=1)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Key` | __ |
| [[/images/property.jpg]] | `Rounds` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `[] Decrypt(byte[] data)` | _Decrypts data._ |
| [[/images/method.jpg]] | `[] DecryptData(byte[] data, byte[] key, int rounds=1)` | _Decrypts data._ |
| [[/images/method.jpg]] | `[] Encrypt(byte[] data)` | _Encrypts data._ |
| [[/images/method.jpg]] | `[] EncryptData(byte[] data, byte[] key, int rounds=1)` | _Encrypts data._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
