# Namespace: default

[node](../wiki/node).default

Utility functions NodeJS

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

**`file`** exports All items directly into one namespace

## Table of contents

### Type aliases

- [EncryptionAlgorithms](../wiki/node.default#encryptionalgorithms)
- [HashAlgorithms](../wiki/node.default#hashalgorithms)

### Functions

- [decodeAndVerify](../wiki/node.default#decodeandverify)
- [decrypt](../wiki/node.default#decrypt)
- [deriveKey](../wiki/node.default#derivekey)
- [encodeAndSign](../wiki/node.default#encodeandsign)
- [encrypt](../wiki/node.default#encrypt)
- [hash](../wiki/node.default#hash)
- [hmacHash](../wiki/node.default#hmachash)

## Type aliases

### EncryptionAlgorithms

Ƭ **EncryptionAlgorithms**: \`aes-${AesLengths}-${AesModes}\`

#### Defined in

[node/crypto/types.ts:14](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/types.ts#L14)

___

### HashAlgorithms

Ƭ **HashAlgorithms**: ``"sha1"`` \| ``"sha256"`` \| ``"sha3-224"`` \| ``"sha3-256"`` \| ``"sha3-384"`` \| ``"sha3-512"`` \| ``"sha384"`` \| ``"sha512"``

#### Defined in

[node/crypto/types.ts:1](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/types.ts#L1)

## Functions

### decodeAndVerify

▸ **decodeAndVerify**(`encodedData`, `algo`, `secretKey`, `enc`, `isSalted?`): `string`

Decodes and verifies data from `encodeAndSign` by decoding `encodedData` into it's original form
and making sure it hasn't been tampered with.

**`remarks`**
This is not a replacement for standard signing. This is meant for an integrity check generated
via a hash to be bundled together into a single piece of data instead of having a seperate hash

**`throws`** Error if the data cannot be verified, i.e the data has been tampered with and the hashes
  don't match

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encodedData` | `Buffer` | Data to decode and verify |
| `algo` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm to use for verification |
| `secretKey` | `string` | Key to use for HMAC-`algo` |
| `enc` | ``"raw"`` | Encoding for `encodedData` |
| `isSalted?` | `boolean` | If a salt was used to hash the data |

#### Returns

`string`

Buffer of decoded contents

#### Defined in

[node/crypto/verify.ts:63](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/verify.ts#L63)

▸ **decodeAndVerify**(`encodedData`, `algo`, `secretKey`, `enc?`, `isSalted?`): `string`

Decodes and verifies data from `encodeAndSign` by decoding `encodedData` into it's original form
and making sure it hasn't been tampered with.

**`remarks`**
This is not a replacement for standard signing. This is meant for an integrity check generated
via a hash to be bundled together into a single piece of data instead of having a seperate hash

**`throws`** Error if the data cannot be verified, i.e the data has been tampered with and the hashes
  don't match

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encodedData` | `string` | Data to decode and verify |
| `algo` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm to use for verification |
| `secretKey` | `string` | Key to use for HMAC-`algo` |
| `enc?` | `BufferEncoding` \| ``"base64url"`` | Encoding for `encodedData` |
| `isSalted?` | `boolean` | If a salt was used to hash the data |

#### Returns

`string`

Buffer of decoded contents

#### Defined in

[node/crypto/verify.ts:87](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/verify.ts#L87)

___

### decrypt

▸ **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc`, `keyLength?`): `Promise`<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `Buffer` | Buffer to decrypt |
| `algo` | [`EncryptionAlgorithms`](../wiki/node.default#encryptionalgorithms) | - |
| `secretKey` | `string` | Secret key for decryption. |
| `enc` | ``"raw"`` | Encoding for the final data. |
| `keyLength?` | `number` | The length of the key used for decryption. In this case, the key length can   be inferred, and is optional. The key length is dependent on the algorithm of choice.    - AES-128 - 128 bits - 16 bytes   - AES-192 - 192 bits - 24 bytes   - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto/decrypt.ts:36](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/decrypt.ts#L36)

▸ **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc`, `keyLength`): `Promise`<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `Buffer` | Buffer to decrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for decryption. |
| `enc` | ``"raw"`` | Encoding for the final data. |
| `keyLength` | `number` | The length of the key used for decryption in **bytes**. The key length is   dependent on the algorithm of choice.    - AES-128 - 128 bits - 16 bytes   - AES-192 - 192 bits - 24 bytes   - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto/decrypt.ts:62](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/decrypt.ts#L62)

▸ **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc?`, `keyLength?`): `Promise`<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `string` | String to decrypt |
| `algo` | [`EncryptionAlgorithms`](../wiki/node.default#encryptionalgorithms) | - |
| `secretKey` | `string` | Secret key for decryption. |
| `enc?` | `BufferEncoding` \| ``"base64url"`` | Encoding for the final data. |
| `keyLength?` | `number` | The length of the key used for decryption. In this case, the key length can   be inferred, and is optional. The key length is dependent on the algorithm of choice.    - AES-128 - 128 bits - 16 bytes   - AES-192 - 192 bits - 24 bytes   - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto/decrypt.ts:88](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/decrypt.ts#L88)

▸ **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc`, `keyLength`): `Promise`<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `string` | String to decrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for decryption. |
| `enc` | `BufferEncoding` \| ``"base64url"`` \| `undefined` | Encoding for the final data. |
| `keyLength` | `number` | The length of the key used for decryption in **bytes**. The key length is   dependent on the algorithm of choice.    - AES-128 - 128 bits - 16 bytes   - AES-192 - 192 bits - 24 bytes   - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto/decrypt.ts:114](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/decrypt.ts#L114)

___

### deriveKey

▸ `Const` **deriveKey**(`secretKey`, `salt`, `keyLength?`, `algorithm?`, `iterations?`): `Promise`<`Buffer`\>

Provides an asynchronous Password-Based Key Derivation Function 2 (PBKDF2) implementation.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `secretKey` | `string` | `undefined` | Secret key for encryption. The key length is dependent on the algorithm of   choice. The key length in bytes (characters) is equal to the key length in bits divided by the   number of bits in a byte (8)    - AES-128 - 16 bytes   - AES-192 - 24 bytes   - AES-256 - 32 bytes |
| `salt` | `Buffer` | `undefined` | Random salt for key. The salt should be as unique as possible. It is recommended   that a salt is random and at least 16 bytes long. |
| `keyLength?` | `number` | `undefined` | - |
| `algorithm` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | `"sha256"` | Digest algorithm |
| `iterations` | `number` | `undefined` | - |

#### Returns

`Promise`<`Buffer`\>

Derived secret key

#### Defined in

[node/crypto/pbkdf2.ts:32](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/pbkdf2.ts#L32)

___

### encodeAndSign

▸ **encodeAndSign**(`data`, `algo`, `secretKey`, `enc`, `shouldSalt?`): `Promise`<`Buffer`\>

Provides a convenient way to do some basic signing with HMAC hashing. The hash for `data` is
first generated with HMAC and `algo`, and then the hash and `data` are put into a single buffer
and returned

**`remarks`**
This is not a replacement for standard signing. This is meant for an integrity check generated
via a hash to be bundled together into a single piece of data instead of having a seperate hash

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `string` \| `Buffer` | Data to sign and encode |
| `algo` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm to use for signing |
| `secretKey` | `string` | Key to use for HMAC-`algo` |
| `enc` | ``"raw"`` | Encoding for the final data |
| `shouldSalt?` | `boolean` | If a random salt should be added to the hash and data |

#### Returns

`Promise`<`Buffer`\>

Buffer of signed contents and their signature

#### Defined in

[node/crypto/sign.ts:33](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/sign.ts#L33)

▸ **encodeAndSign**(`data`, `algo`, `secretKey`, `enc?`, `shouldSalt?`): `Promise`<`string`\>

Provides a convenient way to do some basic signing with HMAC hashing. The hash for `data` is
first generated with HMAC and `algo`, and then the hash and `data` are put into a single buffer
and returned

**`remarks`**
This is not a replacement for standard signing. This is meant for an integrity check generated
via a hash to be bundled together into a single piece of data instead of having a seperate hash

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `string` \| `Buffer` | Data to sign and encode |
| `algo` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm to use for signing |
| `secretKey` | `string` | Key to use for HMAC-`algo` |
| `enc?` | `BufferEncoding` \| ``"base64url"`` | Encoding for the final data |
| `shouldSalt?` | `boolean` | If a random salt should be added to the hash and data |

#### Returns

`Promise`<`string`\>

String of signed contents and their signature, encoded with `enc`

#### Defined in

[node/crypto/sign.ts:56](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/sign.ts#L56)

___

### encrypt

▸ **encrypt**(`contents`, `algo`, `secretKey`, `enc`, `keyLength?`): `Promise`<`Buffer`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | [`EncryptionAlgorithms`](../wiki/node.default#encryptionalgorithms) | - |
| `secretKey` | `string` | Secret key for encryption. |
| `enc` | ``"raw"`` | Encoding for the final data, including the initialization vector and data |
| `keyLength?` | `number` | The length of the key used for encryption in **bytes**. In this case, the key   length can be inferred, and is optional. The key length is dependent on the algorithm of choice.    - AES-128 - 128 bits - 16 bytes   - AES-192 - 192 bits - 24 bytes   - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`<`Buffer`\>

Encrypted contents as a buffer

#### Defined in

[node/crypto/encrypt.ts:36](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/encrypt.ts#L36)

▸ **encrypt**(`contents`, `algo`, `secretKey`, `enc`, `keyLength`): `Promise`<`Buffer`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for encryption. |
| `enc` | ``"raw"`` | Encoding for the final data, including the initialization vector and data |
| `keyLength` | `number` | The length of the key used for encryption in **bytes**. The key length is   dependent on the algorithm of choice.    - AES-128 - 128 bits - 16 bytes   - AES-192 - 192 bits - 24 bytes   - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`<`Buffer`\>

Encrypted contents as a buffer

#### Defined in

[node/crypto/encrypt.ts:62](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/encrypt.ts#L62)

▸ **encrypt**(`contents`, `algo`, `secretKey`, `enc?`, `keyLength?`): `Promise`<`string`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | [`EncryptionAlgorithms`](../wiki/node.default#encryptionalgorithms) | - |
| `secretKey` | `string` | Secret key for encryption. |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |
| `keyLength?` | `number` | The length of the key used for encryption in **bytes**. In this case, the key   length can be inferred, and is optional. The key length is dependent on the algorithm of choice.    - AES-128 - 128 bits - 16 bytes   - AES-192 - 192 bits - 24 bytes   - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`<`string`\>

Encrypted string

#### Defined in

[node/crypto/encrypt.ts:88](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/encrypt.ts#L88)

▸ **encrypt**(`contents`, `algo`, `secretKey`, `enc`, `keyLength`): `Promise`<`string`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for encryption. |
| `enc` | `BufferEncoding` \| `undefined` | Encoding for the final data, including the initialization vector and data |
| `keyLength` | `number` | The length of the key used for encryption in **bytes**. The key length is   dependent on the algorithm of choice.    - AES-128 - 128 bits - 16 bytes   - AES-192 - 192 bits - 24 bytes   - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`<`string`\>

Encrypted string

#### Defined in

[node/crypto/encrypt.ts:114](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/encrypt.ts#L114)

___

### hash

▸ **hash**(`contents`, `algo`, `enc`): `Buffer`

Hashes contents with algorithm and outputs them as a buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `crypto.BinaryLike` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `enc` | ``"raw"`` | Encoding of the output |

#### Returns

`Buffer`

Hashed contents as a buffer

#### Defined in

[node/crypto/hash.ts:27](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/hash.ts#L27)

▸ **hash**(`contents`, `algo`, `enc`): `Buffer`

Hashes contents with algorithm and outputs them as a buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `crypto.BinaryLike` | What to hash |
| `algo` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `enc` | ``"raw"`` | Encoding of the output |

#### Returns

`Buffer`

Hashed contents as a buffer

#### Defined in

[node/crypto/hash.ts:39](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/hash.ts#L39)

▸ **hash**(`contents`, `algo`, `enc?`): `string`

Hashes contents with algorithm and outputs them based on `enc`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `crypto.BinaryLike` | What to hash |
| `algo` | `string` \| [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `enc?` | `BufferEncoding` \| ``"base64url"`` | Encoding of the output, default hex |

#### Returns

`string`

Hashed contents encoded with `enc`

#### Defined in

[node/crypto/hash.ts:51](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/hash.ts#L51)

▸ **hash**(`contents`, `algo`, `enc?`): `string`

Hashes contents with algorithm and outputs them based on `enc`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `crypto.BinaryLike` | What to hash |
| `algo` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `enc?` | `BufferEncoding` \| ``"base64url"`` | Encoding of the output, default hex |

#### Returns

`string`

Hashed contents encoded with `enc`

#### Defined in

[node/crypto/hash.ts:67](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/hash.ts#L67)

___

### hmacHash

▸ **hmacHash**(`contents`, `algo`, `secretKey`, `enc`): `Buffer`

Hashes contents with algorithm, salts them with `secretKey` and HMAC, and output a buffer of the
hashed contents

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `crypto.BinaryLike` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `enc` | ``"raw"`` | - |

#### Returns

`Buffer`

Hashed contents as a buffer

#### Defined in

[node/crypto/hmacHash.ts:29](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/hmacHash.ts#L29)

▸ **hmacHash**(`contents`, `algo`, `secretKey`, `enc`): `Buffer`

Hashes contents with algorithm, salts them with `secretKey` and HMAC, and output a buffer of the
hashed contents

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `crypto.BinaryLike` | What to hash |
| `algo` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `enc` | ``"raw"`` | - |

#### Returns

`Buffer`

Hashed contents as a buffer

#### Defined in

[node/crypto/hmacHash.ts:48](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/hmacHash.ts#L48)

▸ **hmacHash**(`contents`, `algo`, `secretKey`, `enc?`): `string`

Hashes contents with algorithm, salts them with secretKey and HMAC, and outputs them based on `enc`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `crypto.BinaryLike` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `enc?` | `BufferEncoding` \| ``"base64url"`` | Encoding of the output |

#### Returns

`string`

Hashed contents

#### Defined in

[node/crypto/hmacHash.ts:66](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/hmacHash.ts#L66)

▸ **hmacHash**(`contents`, `algo`, `secretKey`, `enc?`): `string`

Hashes contents with algorithm, salts them with secretKey and HMAC, and outputs them based on `enc`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `crypto.BinaryLike` | What to hash |
| `algo` | [`HashAlgorithms`](../wiki/node.default#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms   supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will   display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `enc?` | `BufferEncoding` \| ``"base64url"`` | Encoding of the output |

#### Returns

`string`

Hashed contents

#### Defined in

[node/crypto/hmacHash.ts:84](https://github.com/Luke-zhang-04/utils/blob/6f5f871/src/node/crypto/hmacHash.ts#L84)
