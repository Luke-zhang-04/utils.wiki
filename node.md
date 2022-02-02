# Module: node

Utility functions for NodeJS

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

**`file`** exports All items directly into one namespace, plus a default export

## Table of contents

### References

- [decodeAndVerify](../wiki/node#decodeandverify)
- [decrypt](../wiki/node#decrypt)
- [deriveKey](../wiki/node#derivekey)
- [encodeAndSign](../wiki/node#encodeandsign)
- [encrypt](../wiki/node#encrypt)
- [hash](../wiki/node#hash)
- [hmacHash](../wiki/node#hmachash)

### Namespaces

- [default](../wiki/node.default)

### Type aliases

- [EncryptionAlgorithms](../wiki/node#encryptionalgorithms)
- [HashAlgorithms](../wiki/node#hashalgorithms)

### Functions

- [fetchWithTimeout](../wiki/node#fetchwithtimeout)

## References

### decodeAndVerify

Re-exports: [decodeAndVerify](../wiki/node.default#decodeandverify)

___

### decrypt

Re-exports: [decrypt](../wiki/node.default#decrypt)

___

### deriveKey

Re-exports: [deriveKey](../wiki/node.default#derivekey)

___

### encodeAndSign

Re-exports: [encodeAndSign](../wiki/node.default#encodeandsign)

___

### encrypt

Re-exports: [encrypt](../wiki/node.default#encrypt)

___

### hash

Re-exports: [hash](../wiki/node.default#hash)

___

### hmacHash

Re-exports: [hmacHash](../wiki/node.default#hmachash)

## Type aliases

### EncryptionAlgorithms

Ƭ **EncryptionAlgorithms**: \`aes-${AesLengths}-${AesModes}\`

#### Defined in

[node/crypto/types.ts:14](https://github.com/Luke-zhang-04/utils/blob/a76300d/src/node/crypto/types.ts#L14)

___

### HashAlgorithms

Ƭ **HashAlgorithms**: ``"sha1"`` \| ``"sha256"`` \| ``"sha3-224"`` \| ``"sha3-256"`` \| ``"sha3-384"`` \| ``"sha3-512"`` \| ``"sha384"`` \| ``"sha512"``

#### Defined in

[node/crypto/types.ts:1](https://github.com/Luke-zhang-04/utils/blob/a76300d/src/node/crypto/types.ts#L1)

## Functions

### fetchWithTimeout

▸ `Const` **fetchWithTimeout**(`resource`, `__namedParameters?`): `Promise`<`Response`\>

Fetch API with timeout

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `resource` | `RequestInfo` | Resource to fetch |
| `__namedParameters` | `FetchOptions` | - |

#### Returns

`Promise`<`Response`\>

Response

#### Defined in

[node/fetch.ts:27](https://github.com/Luke-zhang-04/utils/blob/a76300d/src/node/fetch.ts#L27)
