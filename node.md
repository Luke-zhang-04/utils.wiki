# Module: node

Utility functions for NodeJS

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

**`file`** exports All items directly into one namespace, plus a default export

## Table of contents

### Namespaces

- [default](../wiki/node.default)

### Functions

- [decrypt](../wiki/node#decrypt)
- [deriveKey](../wiki/node#derivekey)
- [encrypt](../wiki/node#encrypt)
- [hash](../wiki/node#hash)
- [hmacHash](../wiki/node#hmachash)

## Functions

### decrypt

▸ `Const` **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc?`): `Promise`<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `string` | String to decrypt |
| `algo` | `EncryptionAlgorithms` | - |
| `secretKey` | `string` | Secret key for decryption - The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |

#### Returns

`Promise`<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto.ts:199](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L199)

▸ `Const` **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc?`): `Promise`<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `string` | String to decrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for decryption - The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |

#### Returns

`Promise`<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto.ts:199](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L199)

___

### deriveKey

▸ `Const` **deriveKey**(`secretKey`, `salt`, `algorithm?`): `Promise`<`Buffer`\>

Provides an asynchronous Password-Based Key Derivation Function 2 (PBKDF2) implementation.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `secretKey` | `string` | `undefined` | Secret key for encryption. The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `salt` | `Buffer` | `undefined` | Random salt for key. The salt should be as unique as possible. It is recommended   that a salt is random and at least 16 bytes long. |
| `algorithm` | `HashAlgorithms` | `"sha256"` | Digest algorithm |

#### Returns

`Promise`<`Buffer`\>

Derived secret key

#### Defined in

[node/crypto.ts:113](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L113)

___

### encrypt

▸ `Const` **encrypt**(`contents`, `algo`, `secretKey`, `enc?`): `Promise`<`string`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | `EncryptionAlgorithms` | - |
| `secretKey` | `string` | Secret key for encryption. The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |

#### Returns

`Promise`<`string`\>

Encrypted string

#### Defined in

[node/crypto.ts:149](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L149)

▸ `Const` **encrypt**(`contents`, `algo`, `secretKey`, `enc?`): `Promise`<`string`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for encryption. The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |

#### Returns

`Promise`<`string`\>

Encrypted string

#### Defined in

[node/crypto.ts:149](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L149)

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

[node/crypto.ts:42](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L42)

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

[node/crypto.ts:42](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L42)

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

[node/crypto.ts:72](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L72)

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

[node/crypto.ts:72](https://github.com/Luke-zhang-04/utils/blob/d9b282e/src/node/crypto.ts#L72)
