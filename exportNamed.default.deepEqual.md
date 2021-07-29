# Namespace: deepEqual

[exportNamed](../wiki/exportNamed).[default](../wiki/exportNamed.default).deepEqual

Utils that check for deep equality

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [isEqual](../wiki/exportNamed.default.deepEqual#isequal)
- [isEqualArray](../wiki/exportNamed.default.deepEqual#isequalarray)
- [isEqualObject](../wiki/exportNamed.default.deepEqual#isequalobject)

## Functions

### isEqual

▸ `Const` **isEqual**(`val1`, `val2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if val1 and val2 are equal. Works like lodash isEqual, and is just as fast.

BEFORE YOU USE THIS: think to yourself, "Do I need this?" If there's another way, it's problably
faster. Deep equality checking is a very constly operation and should be used sparingly

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `val1` | `unknown` | Value to check for equality |
| `val2` | `unknown` | Value to compare against val1 |
| `maxDepth` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two   values are simply compared with `===`. By default, it is set to Infinity. It may be a good   idea to set this value to prevent a catastrophe. |
| `maxLength` | `number` | Max length of an array to crawl. If max length is reached, two arrays will   simply be compared with `===`. By default, it is set to Infinity. It may be a good idea to set   this value to prevent a catastrophe. |

#### Returns

`boolean`

If val1 is deeply equal to val2

#### Defined in

[deepEqual.ts:28](https://github.com/Luke-zhang-04/utils/blob/242146e/src/deepEqual.ts#L28)

___

### isEqualArray

▸ `Const` **isEqualArray**(`obj1`, `obj2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if arr1 and arr2 are equal, given that they are both arrays

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj1` | `unknown`[] | - |
| `obj2` | `unknown`[] | - |
| `maxDepth` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two   values are simply compared with `===`. By default, it is set to Infinity. It may be a good   idea to set this value to prevent a catastrophe. |
| `maxLength` | `number` | Max length of an array to crawl. If max length is reached, two arrays will   simply be compared with `===`. By default, it is set to Infinity. It may be a good idea to set   this value to prevent a catastrophe. |

#### Returns

`boolean`

If arr1 is deeply equal to arr2

#### Defined in

[deepEqual.ts:108](https://github.com/Luke-zhang-04/utils/blob/242146e/src/deepEqual.ts#L108)

___

### isEqualObject

▸ `Const` **isEqualObject**(`obj1`, `obj2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if obj1 and obj2 are equal, given that they are both arrays

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj1` | `object` | Object to check for equality |
| `obj2` | `object` | Object to compare against val1 |
| `maxDepth` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two   values are simply compared with `===`. By default, it is set to Infinity. It may be a good   idea to set this value to prevent a catastrophe. |
| `maxLength` | `number` | Max length of an array to crawl. If max length is reached, two arrays will   simply be compared with `===`. By default, it is set to Infinity. It may be a good idea to set   this value to prevent a catastrophe. |

#### Returns

`boolean`

If obj1 is deeply equal to obj2

#### Defined in

[deepEqual.ts:69](https://github.com/Luke-zhang-04/utils/blob/242146e/src/deepEqual.ts#L69)
