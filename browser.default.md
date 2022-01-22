# Namespace: default

[browser](../wiki/browser).default

Utility functions the web

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

**`file`** exports All items directly into one namespace

## Table of contents

### Functions

- [fetchWithTimeout](../wiki/browser.default#fetchwithtimeout)
- [hash](../wiki/browser.default#hash)
- [hmacHash](../wiki/browser.default#hmachash)
- [toBase64](../wiki/browser.default#tobase64)
- [toHex](../wiki/browser.default#tohex)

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

[browser/fetch.ts:24](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/browser/fetch.ts#L24)

___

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

[browser/crypto.ts:23](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/browser/crypto.ts#L23)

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

[browser/crypto.ts:48](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/browser/crypto.ts#L48)

___

### toBase64

▸ `Const` **toBase64**(`bytes`): `string`

Converts a byte array to a base64 string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `bytes` | `Uint8Array` \| `Uint8ClampedArray` \| `Uint16Array` \| `Uint32Array` \| `Int8Array` \| `Int16Array` \| `Int32Array` \| `Float32Array` \| `Float64Array` | Converts byte array to a base64 string |

#### Returns

`string`

String with base64 encoding, not URL safe

#### Defined in

[browser/encoding.ts:17](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/browser/encoding.ts#L17)

___

### toHex

▸ `Const` **toHex**(`bytes`): `string`

Converts a byte array to a hex string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `bytes` | `Uint8Array` \| `Uint8ClampedArray` \| `Uint16Array` \| `Uint32Array` \| `Int8Array` \| `Int16Array` \| `Int32Array` \| `Float32Array` \| `Float64Array` | Converts byte array to a hex string |

#### Returns

`string`

String with hex encoding

#### Defined in

[browser/encoding.ts:36](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/browser/encoding.ts#L36)
