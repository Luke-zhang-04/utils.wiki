# Namespace: encoding

[browser/exportNamed](../wiki/browser.exportNamed).[default](../wiki/browser.exportNamed.default).encoding

Cryptography related utils

Wraps the existing SubtleCrypto API

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [toBase64](../wiki/browser.exportNamed.default.encoding#tobase64)
- [toHex](../wiki/browser.exportNamed.default.encoding#tohex)

## Functions

### toBase64

▸ `Const` **toBase64**(`bytes`): `string`

Converts a byte array to a base64 string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `bytes` | `Int8Array` \| `Int16Array` \| `Int32Array` \| `Uint8Array` \| `Uint16Array` \| `Uint32Array` \| `Uint8ClampedArray` \| `Float32Array` \| `Float64Array` | Converts byte array to a base64 string |

#### Returns

`string`

String with base64 encoding, not URL safe

#### Defined in

[browser/encoding.ts:17](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/browser/encoding.ts#L17)

___

### toHex

▸ `Const` **toHex**(`bytes`): `string`

Converts a byte array to a hex string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `bytes` | `Int8Array` \| `Int16Array` \| `Int32Array` \| `Uint8Array` \| `Uint16Array` \| `Uint32Array` \| `Uint8ClampedArray` \| `Float32Array` \| `Float64Array` | Converts byte array to a hex string |

#### Returns

`string`

String with hex encoding

#### Defined in

[browser/encoding.ts:36](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/browser/encoding.ts#L36)
