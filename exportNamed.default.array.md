# Namespace: array

[exportNamed](../wiki/exportNamed).[default](../wiki/exportNamed.default).array

Array related utils

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [arrayToChunks](../wiki/exportNamed.default.array#arraytochunks)
- [count](../wiki/exportNamed.default.array#count)
- [filter](../wiki/exportNamed.default.array#filter)
- [filterMap](../wiki/exportNamed.default.array#filtermap)

## Functions

### arrayToChunks

▸ **arrayToChunks**<`T`\>(`array`, `chunkSize?`): `Generator`<`T`[], `void`, `void`\>

Splits an array into chunks

**`example`**

```ts
Array.from(arrayToChunks([1, 2, 3, 4, 5, 5])) // [[1, 2, 3], [4, 5, 6]]
Array.from(arrayToChunks([1, 2, 3, 4, 5, 5], 2)) // [[1, 2], [3, 4], [5, 6]]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of items in the array |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `array` | `T`[] | `undefined` | Array to split |
| `chunkSize` | `number` | `3` | Size of array chunks |

#### Returns

`Generator`<`T`[], `void`, `void`\>

Generator of each chunk

#### Defined in

[array.ts:24](https://github.com/Luke-zhang-04/utils/blob/242146e/src/array.ts#L24)

___

### count

▸ `Const` **count**<`T`\>(`array`, `predicate`, `max?`): `number`

Counts items in array that match the predicate

**`example`**

```ts
const array = [true, true, true, false, false, false, false]
count(array, (val) => val) // 3
count(array, (val) => !val) // 4
count(array, (val) => !val, 2) // 2
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of value in the array |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `array` | `T`[] | Array to count items from |
| `predicate` | (`value`: `T`) => `unknown` | - |
| `max` | `number` | Max number of items to count |

#### Returns

`number`

Number of counted items

#### Defined in

[array.ts:48](https://github.com/Luke-zhang-04/utils/blob/242146e/src/array.ts#L48)

___

### filter

▸ **filter**<`T`\>(`array`, `predicate`, `maxSize?`): `Generator`<`T`, `void`, `void`\>

Array.filter equivalent with size limit

**`example`**

```ts
const array = [true, true, true, false, false, false, false]
Array.from(filter(array, (val) => val)) // [true, true, true]
Array.from(filter(array, (val) => val, 2)) // [true, true]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of values in the array |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `array` | `T`[] | Array to filter |
| `predicate` | (`value`: `T`, `index`: `number`, `array`: `T`[]) => `unknown` | Function to determine if item is filtered out or not |
| `maxSize` | `number` | Max number of items in filter; stop after this number is reached |

#### Returns

`Generator`<`T`, `void`, `void`\>

Generator of each item that isn't filtered and within the limit

#### Defined in

[array.ts:81](https://github.com/Luke-zhang-04/utils/blob/242146e/src/array.ts#L81)

___

### filterMap

▸ **filterMap**<`T`, `K`\>(`array`, `callbackFn`): `Generator`<`K`, `void`, `void`\>

Map and filter in one loop

**`example`**

```ts
const array = [true, true, true, false, false, false, false]
Array.from(
    filterMap(array, (val, index) => ({
        shouldInclude: val,
        value: index,
    })),
) // [0, 1, 2]
Array.from(
    filterMap(array, (val, index) => ({
        shouldInclude: !val,
        value: index,
    })),
) // [3, 4, 5, 6]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of original values in the array |
| `K` | Typeof the new, filtered and mapped values |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `array` | `T`[] | Array to filter and map |
| `callbackFn` | `FilterMapCallback`<`T`, `K`\> | Callback to call on every item, which should return an object that indicates   whether or not the value should be shouldIncluded, and what the new value is |

#### Returns

`Generator`<`K`, `void`, `void`\>

Generator of each item that goes through callbackFn

#### Defined in

[array.ts:145](https://github.com/Luke-zhang-04/utils/blob/242146e/src/array.ts#L145)
