# Module: index

## Table of contents

### References

- [default](../wiki/index#default)

### Functions

- [arrayToChunks](../wiki/index#arraytochunks)
- [baseGcd](../wiki/index#basegcd)
- [capitalizeFirst](../wiki/index#capitalizefirst)
- [count](../wiki/index#count)
- [filter](../wiki/index#filter)
- [filterMap](../wiki/index#filtermap)
- [gcd](../wiki/index#gcd)
- [getPrimesUpTo](../wiki/index#getprimesupto)
- [inlineTry](../wiki/index#inlinetry)
- [inlineTryPromise](../wiki/index#inlinetrypromise)
- [isEqual](../wiki/index#isequal)
- [isEqualArray](../wiki/index#isequalarray)
- [isEqualObject](../wiki/index#isequalobject)
- [isErrorLike](../wiki/index#iserrorlike)
- [isPrime](../wiki/index#isprime)
- [omit](../wiki/index#omit)
- [pick](../wiki/index#pick)
- [toTitleCase](../wiki/index#totitlecase)

## References

### default

Renames and exports: [exportAll](../wiki/exportAll)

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

[array.ts:25](https://github.com/Luke-zhang-04/utils/blob/6390598/src/array.ts#L25)

___

### baseGcd

▸ `Const` **baseGcd**(`first`, `second`): `number`

Recursive implementation of Euclid's GCD algorithm

**`example`**

```ts
baseGcd(10, 100) // 10
baseGcd(128, 64) // 64
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `first` | `number` | First number to get GCD for |
| `second` | `number` | - |

#### Returns

`number`

Gcd of first and second

#### Defined in

[math.ts:21](https://github.com/Luke-zhang-04/utils/blob/6390598/src/math.ts#L21)

___

### capitalizeFirst

▸ `Const` **capitalizeFirst**(`str`): `string`

Capitalizes the first letter of a string

**`example`**

```ts
capitalizeFirst("hello") // "Hello"
capitalizeFist("WORLD") // "WORLD"
capitalizeFirst("hello world!") // "Hello world!"
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | String to apply capitalization to |

#### Returns

`string`

String with first letter capitalized

#### Defined in

[string.ts:21](https://github.com/Luke-zhang-04/utils/blob/6390598/src/string.ts#L21)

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

[array.ts:49](https://github.com/Luke-zhang-04/utils/blob/6390598/src/array.ts#L49)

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

[array.ts:82](https://github.com/Luke-zhang-04/utils/blob/6390598/src/array.ts#L82)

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

[array.ts:146](https://github.com/Luke-zhang-04/utils/blob/6390598/src/array.ts#L146)

___

### gcd

▸ `Const` **gcd**(...`numbers`): `number`

Computes the GCD using array reduce and Euclid's GCD algorithm

**`example`**

```ts
gcd(10, 20, 30) // 10
gcd(13924, 1249, 123, 3) // 1
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...numbers` | [`number`, `number`, ...number[]] | All the numbers to get the GCD for - must include at least 2 numbers |

#### Returns

`number`

The gcd of all the numbers

#### Defined in

[math.ts:42](https://github.com/Luke-zhang-04/utils/blob/6390598/src/math.ts#L42)

___

### getPrimesUpTo

▸ **getPrimesUpTo**(`max`): `Generator`<`number`\>

Generates all prime numbers up to `max` using the Sieve of Eratosthenes

**`example`**

```ts
Array.from(getPrimesUpTo(30)) // [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
Array.from(getPrimseUpTo(10)) // [2, 3, 5, 7]
Array.from(getPrimseUpTo(7)) // [2, 3, 5]
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `max` | `number` | Prime number to go up to |

#### Returns

`Generator`<`number`\>

Generator of each prime number

#### Defined in

[math.ts:85](https://github.com/Luke-zhang-04/utils/blob/6390598/src/math.ts#L85)

___

### inlineTry

▸ `Const` **inlineTry**<`T`\>(`func`, `shouldKeepError`): `undefined` \| `T`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `func` | () => `T` |
| `shouldKeepError` | ``false`` |

#### Returns

`undefined` \| `T`

#### Defined in

[try.ts:47](https://github.com/Luke-zhang-04/utils/blob/6390598/src/try.ts#L47)

▸ `Const` **inlineTry**<`T`\>(`func`, `shouldKeepError?`): `T` \| `Error`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `func` | () => `T` |
| `shouldKeepError?` | ``true`` |

#### Returns

`T` \| `Error`

#### Defined in

[try.ts:47](https://github.com/Luke-zhang-04/utils/blob/6390598/src/try.ts#L47)

___

### inlineTryPromise

▸ `Const` **inlineTryPromise**<`T`\>(`func`, `shouldKeepError`): `Promise`<`undefined` \| `T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `func` | () => `Promise`<`T`\> |
| `shouldKeepError` | ``false`` |

#### Returns

`Promise`<`undefined` \| `T`\>

#### Defined in

[try.ts:104](https://github.com/Luke-zhang-04/utils/blob/6390598/src/try.ts#L104)

▸ `Const` **inlineTryPromise**<`T`\>(`func`, `shouldKeepError?`): `Promise`<`Error` \| `T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `func` | () => `Promise`<`T`\> |
| `shouldKeepError?` | ``true`` |

#### Returns

`Promise`<`Error` \| `T`\>

#### Defined in

[try.ts:104](https://github.com/Luke-zhang-04/utils/blob/6390598/src/try.ts#L104)

___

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

[deepEqual.ts:26](https://github.com/Luke-zhang-04/utils/blob/6390598/src/deepEqual.ts#L26)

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

[deepEqual.ts:106](https://github.com/Luke-zhang-04/utils/blob/6390598/src/deepEqual.ts#L106)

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

[deepEqual.ts:67](https://github.com/Luke-zhang-04/utils/blob/6390598/src/deepEqual.ts#L67)

___

### isErrorLike

▸ `Const` **isErrorLike**(`obj`): obj is object

Check if error like (i.e has the name and message properties, both of which are strings)

**`example`**

```ts
isErrorLike(new Error()) // True
isErrorLike({name: "Error!", message: "This is an error", other: 0}) // True
isErrorLike({}) // False
isErrorLike({name: "Error", message: null}) // False

// Works as a typguard
const something = {name: "Error", message: "This is an error"} as unknown

if (isErrorLike(something)) {
    console.log(something.name) // No Typescript error
}
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `unknown` | Object to check |

#### Returns

obj is object

If object is error-like

#### Defined in

[typeGuards.ts:29](https://github.com/Luke-zhang-04/utils/blob/6390598/src/typeGuards.ts#L29)

___

### isPrime

▸ `Const` **isPrime**(`num`): `boolean`

Checks if a number is prime

**`example`**

```ts
isPrime(2) // true
isPrime(10) // false
isPrime(31) // true
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `num` | `number` | Number to check |

#### Returns

`boolean`

If `num` is prime or not

#### Defined in

[math.ts:59](https://github.com/Luke-zhang-04/utils/blob/6390598/src/math.ts#L59)

___

### omit

▸ `Const` **omit**<`T`, `K`\>(`obj`, ...`keys`): `Omit`<`T`, `K`[`number`]\>

Omits values from an object and creates a new object

**`example`**

```ts
omit({a: 1, b: 2, c: 3}, "a", "b") // {c: 3}
```

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Object` | Type of the object to omit items from |
| `K` | extends keyof `T`[] | Type of the keys used to omit items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `T` | Object to omit keys from |
| `...keys` | `K` | Keys to omit |

#### Returns

`Omit`<`T`, `K`[`number`]\>

Object from omitted values

#### Defined in

[object.ts:52](https://github.com/Luke-zhang-04/utils/blob/6390598/src/object.ts#L52)

___

### pick

▸ `Const` **pick**<`T`, `K`\>(`obj`, ...`keys`): `Pick`<`T`, `K`[`number`]\>

Picks values from an object and creates a new object

**`example`**

```ts
pick({a: 1, b: 2, c: 3}, "a", "b") // {a: 1, b: 2}
```

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Object` | Type of the object to pick items from |
| `K` | extends keyof `T`[] | Type of the keys used to pick out items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `T` | Object to pick keys from |
| `...keys` | `K` | Keys to pick |

#### Returns

`Pick`<`T`, `K`[`number`]\>

Object from picked values

#### Defined in

[object.ts:22](https://github.com/Luke-zhang-04/utils/blob/6390598/src/object.ts#L22)

___

### toTitleCase

▸ `Const` **toTitleCase**(`str`): `string`

Converts a string to title case, i.e the first letter of each "word" is capitalized, and the
rest converted to lowercase

**`example`**

```ts
toTitleCase("hello world!") // "Hello World"
toTitleCase("This is a Title") // "This Is A Title"
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | String to apply capitalizations to |

#### Returns

`string`

String in title case

#### Defined in

[string.ts:38](https://github.com/Luke-zhang-04/utils/blob/6390598/src/string.ts#L38)
