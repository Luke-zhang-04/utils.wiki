# Module: node

## Table of contents

### Namespaces

- [default](../wiki/node.default)

### Type Aliases

- [EncryptionAlgorithms](../wiki/node#encryptionalgorithms)
- [HashAlgorithms](../wiki/node#hashalgorithms)
- [JWTHashAlgorithms](../wiki/node#jwthashalgorithms)

### Functions

- [decodeAndVerify](../wiki/node#decodeandverify)
- [decrypt](../wiki/node#decrypt)
- [deriveKey](../wiki/node#derivekey)
- [encodeAndSign](../wiki/node#encodeandsign)
- [encrypt](../wiki/node#encrypt)
- [fetchWithTimeout](../wiki/node#fetchwithtimeout)
- [hash](../wiki/node#hash)
- [hmacHash](../wiki/node#hmachash)

## Type Aliases

### EncryptionAlgorithms

Ƭ **EncryptionAlgorithms**: \`aes-$\{AesLengths}-$\{AesModes}\`

#### Defined in

[node/crypto/types.ts:16](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/types.ts#L16)

___

### HashAlgorithms

Ƭ **HashAlgorithms**: ``"sha1"`` \| ``"sha256"`` \| ``"sha384"`` \| ``"sha512"`` \| ``"sha3-224"`` \| ``"sha3-256"`` \| ``"sha3-384"`` \| ``"sha3-512"``

#### Defined in

[node/crypto/types.ts:1](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/types.ts#L1)

___

### JWTHashAlgorithms

Ƭ **JWTHashAlgorithms**: ``"sha256"`` \| ``"sha384"`` \| ``"sha512"``

#### Defined in

[node/crypto/types.ts:11](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/types.ts#L11)

## Functions

### decodeAndVerify

▸ **decodeAndVerify**(`encodedData`, `algo`, `secretKey`): `Object`

Decodes and verifies data from `encodeAndSign` by decoding `encodedData` into it's original form
and making sure it hasn't been tampered with. Data should've been signed according to the [JWT
spec](https://datatracker.ietf.org/doc/html/rfc7519), but note that this is only a partial
implementation. Only `HS256`, `HS384`, and `HS512` are supported hash algorithms.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encodedData` | `string` \| [header: Buffer, payload: Buffer, hash: Buffer] | Data to decode and verify |
| `algo` | [`JWTHashAlgorithms`](../wiki/node#jwthashalgorithms) | Algorithm to use for verification |
| `secretKey` | `string` | Key to use for HMAC-`algo` |

#### Returns

`Object`

Buffer of decoded contents

**`Throws`**

Error if the data cannot be verified, i.e the data has been tampered with and the hashes
  don't match

#### Defined in

[node/crypto/verify.ts:33](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/verify.ts#L33)

___

### decrypt

▸ **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc`, `keyLength?`): `Promise`\<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `Buffer` | Buffer to decrypt |
| `algo` | ``"aes-128-cbc"`` \| ``"aes-128-ctr"`` \| ``"aes-128-gcm"`` \| ``"aes-192-cbc"`` \| ``"aes-192-ctr"`` \| ``"aes-192-gcm"`` \| ``"aes-256-cbc"`` \| ``"aes-256-ctr"`` \| ``"aes-256-gcm"`` | - |
| `secretKey` | `string` | Secret key for decryption. |
| `enc` | ``"raw"`` | Encoding for the final data. |
| `keyLength?` | `number` | The length of the key used for decryption. In this case, the key length can be inferred, and is optional. The key length is dependent on the algorithm of choice. - AES-128 - 128 bits - 16 bytes - AES-192 - 192 bits - 24 bytes - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`\<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto/decrypt.ts:34](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/decrypt.ts#L34)

▸ **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc`, `keyLength`): `Promise`\<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `Buffer` | Buffer to decrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for decryption. |
| `enc` | ``"raw"`` | Encoding for the final data. |
| `keyLength` | `number` | The length of the key used for decryption in **bytes**. The key length is dependent on the algorithm of choice. - AES-128 - 128 bits - 16 bytes - AES-192 - 192 bits - 24 bytes - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`\<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto/decrypt.ts:60](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/decrypt.ts#L60)

▸ **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc?`, `keyLength?`): `Promise`\<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `string` | String to decrypt |
| `algo` | ``"aes-128-cbc"`` \| ``"aes-128-ctr"`` \| ``"aes-128-gcm"`` \| ``"aes-192-cbc"`` \| ``"aes-192-ctr"`` \| ``"aes-192-gcm"`` \| ``"aes-256-cbc"`` \| ``"aes-256-ctr"`` \| ``"aes-256-gcm"`` | - |
| `secretKey` | `string` | Secret key for decryption. |
| `enc?` | `BufferEncoding` | Encoding for the final data. |
| `keyLength?` | `number` | The length of the key used for decryption. In this case, the key length can be inferred, and is optional. The key length is dependent on the algorithm of choice. - AES-128 - 128 bits - 16 bytes - AES-192 - 192 bits - 24 bytes - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`\<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto/decrypt.ts:86](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/decrypt.ts#L86)

▸ **decrypt**(`encryptedData`, `algo`, `secretKey`, `enc`, `keyLength`): `Promise`\<`string`\>

Decrypts encryptedData with an initialization vector, algorithm, and secretKey

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encryptedData` | `string` | String to decrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for decryption. |
| `enc` | `undefined` \| `BufferEncoding` | Encoding for the final data. |
| `keyLength` | `number` | The length of the key used for decryption in **bytes**. The key length is dependent on the algorithm of choice. - AES-128 - 128 bits - 16 bytes - AES-192 - 192 bits - 24 bytes - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`\<`string`\>

Object with the decrypted data in string form

#### Defined in

[node/crypto/decrypt.ts:112](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/decrypt.ts#L112)

___

### deriveKey

▸ **deriveKey**(`secretKey`, `salt`, `keyLength?`, `algorithm?`, `iterations?`): `Promise`\<`Buffer`\>

Provides an asynchronous Password-Based Key Derivation Function 2 (PBKDF2) implementation.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `secretKey` | `string` | `undefined` | Secret key for encryption. The key length is dependent on the algorithm of choice. The key length in bytes (characters) is equal to the key length in bits divided by the number of bits in a byte (8) - AES-128 - 16 bytes - AES-192 - 24 bytes - AES-256 - 32 bytes |
| `salt` | `Buffer` | `undefined` | Random salt for key. The salt should be as unique as possible. It is recommended that a salt is random and at least 16 bytes long. |
| `keyLength?` | `number` | `undefined` | - |
| `algorithm` | [`HashAlgorithms`](../wiki/node#hashalgorithms) | `"sha256"` | Digest algorithm |
| `iterations` | `number` | `defaultIterations` | - |

#### Returns

`Promise`\<`Buffer`\>

Derived secret key

#### Defined in

[node/crypto/pbkdf2.ts:30](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/pbkdf2.ts#L30)

___

### encodeAndSign

▸ **encodeAndSign**(`data`, `algo`, `secretKey`, `enc`, `shouldSalt?`): `Promise`\<[header: Buffer, body: Buffer, hash: Buffer]\>

Provides a convenient way to assign a one-way signature to a piece of data. This is a partial
implementation of the [JWT spec](https://datatracker.ietf.org/doc/html/rfc7519), and is not
meant for authentication (you would want an asymmetric hash and dedicated JWT library). An
example use case for this is generating short-lived URLs.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Object` | Data to sign and encode |
| `algo` | [`JWTHashAlgorithms`](../wiki/node#jwthashalgorithms) | Algorithm to use for signing |
| `secretKey` | `string` | Key to use for HMAC-`algo` |
| `enc` | ``"raw"`` | Encoding for the final data |
| `shouldSalt?` | `string` \| `boolean` | If a random salt should be added to the hash and data. By default, the name of the field is `slt`. A string may be passed to change this name. |

#### Returns

`Promise`\<[header: Buffer, body: Buffer, hash: Buffer]\>

Buffer of signed contents and their signature

#### Defined in

[node/crypto/sign.ts:35](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/sign.ts#L35)

▸ **encodeAndSign**(`data`, `algo`, `secretKey`, `enc?`, `shouldSalt?`): `Promise`\<`string`\>

Provides a convenient way to assign a one-way signature to a piece of data. This is a partial
implementation of the JWT spec, and is not meant for authentication (you would want an
asymmetric hash and dedicated JWT library). An example use case for this is generating
short-lived URLs.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Object` | Data to sign and encode |
| `algo` | [`JWTHashAlgorithms`](../wiki/node#jwthashalgorithms) | Algorithm to use for signing |
| `secretKey` | `string` | Key to use for HMAC-`algo` |
| `enc?` | ``"base64url"`` | Encoding for the final data |
| `shouldSalt?` | `string` \| `boolean` | If a random salt should be added to the hash and data. By default, the name of the field is `slt`. A string may be passed to change this name. |

#### Returns

`Promise`\<`string`\>

String of signed contents and their signature, encoded with `enc`

#### Defined in

[node/crypto/sign.ts:57](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/sign.ts#L57)

___

### encrypt

▸ **encrypt**(`contents`, `algo`, `secretKey`, `enc`, `keyLength?`): `Promise`\<`Buffer`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | ``"aes-128-cbc"`` \| ``"aes-128-ctr"`` \| ``"aes-128-gcm"`` \| ``"aes-192-cbc"`` \| ``"aes-192-ctr"`` \| ``"aes-192-gcm"`` \| ``"aes-256-cbc"`` \| ``"aes-256-ctr"`` \| ``"aes-256-gcm"`` | - |
| `secretKey` | `string` | Secret key for encryption. |
| `enc` | ``"raw"`` | Encoding for the final data, including the initialization vector and data |
| `keyLength?` | `number` | The length of the key used for encryption in **bytes**. In this case, the key length can be inferred, and is optional. The key length is dependent on the algorithm of choice. - AES-128 - 128 bits - 16 bytes - AES-192 - 192 bits - 24 bytes - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`\<`Buffer`\>

Encrypted contents as a buffer

#### Defined in

[node/crypto/encrypt.ts:35](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/encrypt.ts#L35)

▸ **encrypt**(`contents`, `algo`, `secretKey`, `enc`, `keyLength`): `Promise`\<`Buffer`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for encryption. |
| `enc` | ``"raw"`` | Encoding for the final data, including the initialization vector and data |
| `keyLength` | `number` | The length of the key used for encryption in **bytes**. The key length is dependent on the algorithm of choice. - AES-128 - 128 bits - 16 bytes - AES-192 - 192 bits - 24 bytes - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`\<`Buffer`\>

Encrypted contents as a buffer

#### Defined in

[node/crypto/encrypt.ts:61](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/encrypt.ts#L61)

▸ **encrypt**(`contents`, `algo`, `secretKey`, `enc?`, `keyLength?`): `Promise`\<`string`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | ``"aes-128-cbc"`` \| ``"aes-128-ctr"`` \| ``"aes-128-gcm"`` \| ``"aes-192-cbc"`` \| ``"aes-192-ctr"`` \| ``"aes-192-gcm"`` \| ``"aes-256-cbc"`` \| ``"aes-256-ctr"`` \| ``"aes-256-gcm"`` | - |
| `secretKey` | `string` | Secret key for encryption. |
| `enc?` | `BufferEncoding` | Encoding for the final data, including the initialization vector and data |
| `keyLength?` | `number` | The length of the key used for encryption in **bytes**. In this case, the key length can be inferred, and is optional. The key length is dependent on the algorithm of choice. - AES-128 - 128 bits - 16 bytes - AES-192 - 192 bits - 24 bytes - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`\<`string`\>

Encrypted string

#### Defined in

[node/crypto/encrypt.ts:88](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/encrypt.ts#L88)

▸ **encrypt**(`contents`, `algo`, `secretKey`, `enc`, `keyLength`): `Promise`\<`string`\>

Encrypts contents with algorithm, key, and initialization vector (iv)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `string` | What to encrypt |
| `algo` | `string` | - |
| `secretKey` | `string` | Secret key for encryption. |
| `enc` | `undefined` \| `BufferEncoding` | Encoding for the final data, including the initialization vector and data |
| `keyLength` | `number` | The length of the key used for encryption in **bytes**. The key length is dependent on the algorithm of choice. - AES-128 - 128 bits - 16 bytes - AES-192 - 192 bits - 24 bytes - AES-256 - 256 bits - 32 bytes |

#### Returns

`Promise`\<`string`\>

Encrypted string

#### Defined in

[node/crypto/encrypt.ts:114](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/encrypt.ts#L114)

___

### fetchWithTimeout

▸ **fetchWithTimeout**(`resource`, `«destructured»?`): `Promise`\<`Response`\>

Fetch API with timeout

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `resource` | `RequestInfo` | Resource to fetch |
| `«destructured»` | `FetchOptions` | - |

#### Returns

`Promise`\<`Response`\>

Response

#### Defined in

[node/fetch.ts:23](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/fetch.ts#L23)

___

### hash

▸ **hash**(`contents`, `algo`, `enc`): `Buffer`

Hashes contents with algorithm and outputs them as a buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `BinaryLike` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will display the available digest algorithms. |
| `enc` | ``"raw"`` | Encoding of the output |

#### Returns

`Buffer`

Hashed contents as a buffer

#### Defined in

[node/crypto/hash.ts:25](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/hash.ts#L25)

▸ **hash**(`contents`, `algo`, `enc`): `Buffer`

Hashes contents with algorithm and outputs them as a buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `BinaryLike` | What to hash |
| `algo` | [`HashAlgorithms`](../wiki/node#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will display the available digest algorithms. |
| `enc` | ``"raw"`` | Encoding of the output |

#### Returns

`Buffer`

Hashed contents as a buffer

#### Defined in

[node/crypto/hash.ts:37](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/hash.ts#L37)

▸ **hash**(`contents`, `algo`, `enc?`): `string`

Hashes contents with algorithm and outputs them based on `enc`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `BinaryLike` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will display the available digest algorithms. |
| `enc?` | `BufferEncoding` | Encoding of the output, default hex |

#### Returns

`string`

Hashed contents encoded with `enc`

#### Defined in

[node/crypto/hash.ts:49](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/hash.ts#L49)

▸ **hash**(`contents`, `algo`, `enc?`): `string`

Hashes contents with algorithm and outputs them based on `enc`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `BinaryLike` | What to hash |
| `algo` | [`HashAlgorithms`](../wiki/node#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will display the available digest algorithms. |
| `enc?` | `BufferEncoding` | Encoding of the output, default hex |

#### Returns

`string`

Hashed contents encoded with `enc`

#### Defined in

[node/crypto/hash.ts:65](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/hash.ts#L65)

___

### hmacHash

▸ **hmacHash**(`contents`, `algo`, `secretKey`, `enc`): `Buffer`

Hashes contents with algorithm, salts them with `secretKey` and HMAC, and output a buffer of the
hashed contents

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `BinaryLike` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `enc` | ``"raw"`` | - |

#### Returns

`Buffer`

Hashed contents as a buffer

#### Defined in

[node/crypto/hmacHash.ts:27](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/hmacHash.ts#L27)

▸ **hmacHash**(`contents`, `algo`, `secretKey`, `enc`): `Buffer`

Hashes contents with algorithm, salts them with `secretKey` and HMAC, and output a buffer of the
hashed contents

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `BinaryLike` | What to hash |
| `algo` | [`HashAlgorithms`](../wiki/node#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `enc` | ``"raw"`` | - |

#### Returns

`Buffer`

Hashed contents as a buffer

#### Defined in

[node/crypto/hmacHash.ts:46](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/hmacHash.ts#L46)

▸ **hmacHash**(`contents`, `algo`, `secretKey`, `enc?`): `string`

Hashes contents with algorithm, salts them with secretKey and HMAC, and outputs them based on
`enc`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `BinaryLike` | What to hash |
| `algo` | `string` | Algorithm identifier. The algorithm is dependent on the available algorithms supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `enc?` | `BufferEncoding` | Encoding of the output |

#### Returns

`string`

Hashed contents

#### Defined in

[node/crypto/hmacHash.ts:65](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/hmacHash.ts#L65)

▸ **hmacHash**(`contents`, `algo`, `secretKey`, `enc?`): `string`

Hashes contents with algorithm, salts them with secretKey and HMAC, and outputs them based on
`enc`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contents` | `BinaryLike` | What to hash |
| `algo` | [`HashAlgorithms`](../wiki/node#hashalgorithms) | Algorithm identifier. The algorithm is dependent on the available algorithms supported by the version of OpenSSL on the platform. `openssl list -digest-algorithms` will display the available digest algorithms. |
| `secretKey` | `string` | Secret key for hashing |
| `enc?` | `BufferEncoding` | Encoding of the output |

#### Returns

`string`

Hashed contents

#### Defined in

[node/crypto/hmacHash.ts:84](https://github.com/Luke-zhang-04/utils/blob/e6aa7f89cae064db79774e762cd267b6f0b2fa46/src/node/crypto/hmacHash.ts#L84)
