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
| method | ` AesEncryption (byte[] key, int rounds=1)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| property | `Key` | __ |
| property | `Rounds` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| method | `[] Decrypt(byte[] data)` | _Decrypts data._ |
| method | `[] DecryptData(byte[] data, byte[] key, int rounds=1)` | _Decrypts data._ |
| method | `[] Encrypt(byte[] data)` | _Encrypts data._ |
| method | `[] EncryptData(byte[] data, byte[] key, int rounds=1)` | _Encrypts data._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
