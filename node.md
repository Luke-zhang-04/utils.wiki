# Module: node

## Table of contents

### Functions

- [decrypt](../wiki/node#decrypt)
- [encrypt](../wiki/node#encrypt)
- [hash](../wiki/node#hash)
- [hmacHash](../wiki/node#hmachash)

## Functions

### decrypt

▸ `Const` **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc?`, `ivEnc?`): `string`

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `EncryptedData` | Object with `iv` (initialization vector) and the encrypted data in string form |
| `algo` | `EncryptionAlgorithms` | - |
| `secretKey` | `string` | Secret key for decryption - The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |
| `ivEnc?` | `BufferEncoding` | If the initialization vector was created with a different encoding, change it   here. This isn't usually needed |

#### Returns

`string`

Object with the decrypted data in string form

#### Defined in

[node/crypto.ts:173](https://github.com/Luke-zhang-04/utils/blob/6390598/src/node/crypto.ts#L173)

▸ `Const` **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc?`, `ivEnc?`): `string`

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `EncryptedData` | Object with `iv` (initialization vector) and the encrypted data in string form |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for decryption - The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |
| `ivEnc?` | `BufferEncoding` | If the initialization vector was created with a different encoding, change it   here. This isn't usually needed |

#### Returns

`string`

Object with the decrypted data in string form

#### Defined in

[node/crypto.ts:173](https://github.com/Luke-zhang-04/utils/blob/6390598/src/node/crypto.ts#L173)

___

### encrypt

▸ `Const` **encrypt**(`contents`, `algo`, `secretKey`, `enc?`): `EncryptedData`

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | `EncryptionAlgorithms` | - |
| `secretKey` | `string` | Secret key for encryption. The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |

#### Returns

`EncryptedData`

Object with the initialization vector and encrypted data, encoded according to param enc

#### Defined in

[node/crypto.ts:123](https://github.com/Luke-zhang-04/utils/blob/6390598/src/node/crypto.ts#L123)

▸ `Const` **encrypt**(`contents`, `algo`, `secretKey`, `enc?`): `EncryptedData`

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for encryption. The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |

#### Returns

`EncryptedData`

Object with the initialization vector and encrypted data, encoded according to param enc

#### Defined in

[node/crypto.ts:123](https://github.com/Luke-zhang-04/utils/blob/6390598/src/node/crypto.ts#L123)

___

### hash

▸ `Const` **hash**(`contents`, `algo`, `format?`): `string`

Hashes contents with algorithm and outputs them in either hex or base64 form

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `format?` | `BinaryToTextEncoding` | Format; `base64` or `hex` |

#### Returns

`string`

Hashed contents

#### Defined in

[node/crypto.ts:39](https://github.com/Luke-zhang-04/utils/blob/6390598/src/node/crypto.ts#L39)

▸ `Const` **hash**(`contents`, `algo`, `format?`): `string`

Hashes contents with algorithm and outputs them in either hex or base64 form

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to hash |
| `algo` | `HashAlgorithms` | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `format?` | `BinaryToTextEncoding` | Format; `base64` or `hex` |

#### Returns

`string`

Hashed contents

#### Defined in

[node/crypto.ts:39](https://github.com/Luke-zhang-04/utils/blob/6390598/src/node/crypto.ts#L39)

___

### hmacHash

▸ `Const` **hmacHash**(`contents`, `algo`, `secretKey`, `format?`): `string`

Hashes contents with algorithm, salts them with secretKey and HMAC, and outputs them in either
hex or base64 form

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `format?` | `BinaryToTextEncoding` | Format; `base64` or `hex` |

#### Returns

`string`

Hashed contents

#### Defined in

[node/crypto.ts:69](https://github.com/Luke-zhang-04/utils/blob/6390598/src/node/crypto.ts#L69)

▸ `Const` **hmacHash**(`contents`, `algo`, `secretKey`, `format?`): `string`

Hashes contents with algorithm, salts them with secretKey and HMAC, and outputs them in either
hex or base64 form

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to hash |
| `algo` | `HashAlgorithms` | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `format?` | `BinaryToTextEncoding` | Format; `base64` or `hex` |

#### Returns

`string`

Hashed contents

#### Defined in

[node/crypto.ts:69](https://github.com/Luke-zhang-04/utils/blob/6390598/src/node/crypto.ts#L69)
