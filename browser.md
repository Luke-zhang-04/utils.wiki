# Module: browser

Utility functions for the Web

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [hash](../wiki/browser#hash)
- [hmacHash](../wiki/browser#hmachash)
- [urlEncodeBase64](../wiki/browser#urlencodebase64)

## Functions

### hash

▸ `Const` **hash**(`data`, `algo?`, `enc?`): `Promise`<`string`\>

Hashes data with a SHA algorithm

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `data` | `string` | `undefined` | Data to hash |
| `algo` | ``"SHA-1"`` \| ``"SHA-256"`` \| ``"SHA-384"`` \| ``"SHA-512"`` | `"SHA-256"` | Hash algorithm. The only available algorithms are those provided by the `SubtleCrypto` API |
| `enc` | ``"base64"`` \| ``"hex"`` | `"hex"` | Hash digest encoding types. Only hex and base64 are supported |

#### Returns

`Promise`<`string`\>

String of hashed data

#### Defined in

[browser/crypto.ts:27](https://github.com/Luke-zhang-04/utils/blob/6390598/src/browser/crypto.ts#L27)

___

### hmacHash

▸ `Const` **hmacHash**(`data`, `secret`, `algo?`, `enc?`): `Promise`<`string`\>

Salts and hashes data with HMAC and a SHA algorithm

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `data` | `string` | `undefined` | Data to hash |
| `secret` | `string` | `undefined` | Secret to salt the data with |
| `algo` | ``"SHA-1"`` \| ``"SHA-256"`` \| ``"SHA-384"`` \| ``"SHA-512"`` | `"SHA-256"` | Hash algorithm. The only available algorithms are those provided by the `SubtleCrypto` API |
| `enc` | ``"base64"`` \| ``"hex"`` | `"hex"` | Hash digest encoding types. Only hex and base64 are supported |

#### Returns

`Promise`<`string`\>

String of hashed data

#### Defined in

[browser/crypto.ts:54](https://github.com/Luke-zhang-04/utils/blob/6390598/src/browser/crypto.ts#L54)

___

### urlEncodeBase64

▸ `Const` **urlEncodeBase64**(`input`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `string` |

#### Returns

`string`

#### Defined in

[browser/crypto.ts:13](https://github.com/Luke-zhang-04/utils/blob/6390598/src/browser/crypto.ts#L13)
