# Namespace: default

[index](../wiki/index).default

Utility functions

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

**`file`** exports All items directly into one namespace

## Table of contents

### Type aliases

- [IterableValue](../wiki/index.default#iterablevalue)
- [Tuple](../wiki/index.default#tuple)

### Functions

- [accumulate](../wiki/index.default#accumulate)
- [arrayToChunks](../wiki/index.default#arraytochunks)
- [baseGcd](../wiki/index.default#basegcd)
- [capitalizeFirst](../wiki/index.default#capitalizefirst)
- [chain](../wiki/index.default#chain)
- [count](../wiki/index.default#count)
- [cycle](../wiki/index.default#cycle)
- [filter](../wiki/index.default#filter)
- [filterMap](../wiki/index.default#filtermap)
- [gcd](../wiki/index.default#gcd)
- [getPrimesUpTo](../wiki/index.default#getprimesupto)
- [increment](../wiki/index.default#increment)
- [inlineTry](../wiki/index.default#inlinetry)
- [inlineTryPromise](../wiki/index.default#inlinetrypromise)
- [isEqual](../wiki/index.default#isequal)
- [isEqualArray](../wiki/index.default#isequalarray)
- [isEqualObject](../wiki/index.default#isequalobject)
- [isErrorLike](../wiki/index.default#iserrorlike)
- [isObject](../wiki/index.default#isobject)
- [isPrime](../wiki/index.default#isprime)
- [omit](../wiki/index.default#omit)
- [pick](../wiki/index.default#pick)
- [repeat](../wiki/index.default#repeat)
- [toTitleCase](../wiki/index.default#totitlecase)
- [zip](../wiki/index.default#zip)

## Type aliases

### IterableValue

Ƭ **IterableValue**<`T`\>: `Exclude`<`ReturnType`<`ReturnType`<`T`[typeof `Symbol.iterator`]\>[``"next"``]\>, `IteratorReturnResult`<`any`\>\>[``"value"``]

Extracts the value of an iterable

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Iterable`<`any`\> | Iterable to extract value frome |

#### Defined in

[types.ts:28](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/types.ts#L28)

___

### Tuple

Ƭ **Tuple**<`T`, `L`\>: `L` extends `L` ? `number` extends `L` ? `T`[] : `TupleOf`<`T`, `L`, []\> : `never`

Tuple of type `T` with `L` values in it

**`example`**

```ts
type MyTuple = Tuple<string, 3> // [string, string, string]
```

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | Type that the tuple will contain |
| `L` | extends `number` | Length of tuple |

#### Defined in

[types.ts:13](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/types.ts#L13)

## Functions

### accumulate

▸ **accumulate**<`K`\>(`iterable`, `operator?`, `initial?`): `Generator`<`number`, `void`, `void`\>

Make an iterator that returns accumulated sums, or accumulated results of other binary functions
(specified via the optional func argument).

Based on [Python's `itertools.accumulate`
function](https://docs.python.org/3/library/itertools.html#itertools.accumulate)

**`example`**

```ts
Array.from(accumulate([1, 2, 3, 4, 5])) // [1, 3, 6, 10, 15]
Array.from(accumulate([1, 2, 3, 4, 5], undefined, 100)) // [100, 101, 103, 106, 110, 115]
Array.from(accumulate([1, 2, 3, 4, 5], (prev, current) => prev * current)) // [1, 2, 6, 24, 120]
Array.from(accumulate([1, 2, 3, 4, 5], "*") // [1, 2, 6, 24, 120]
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends `Iterable`<`number`, `K`\>`Iterable`<`number`\> |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `iterable` | `K` | `undefined` | Iterable to accumulate values of |
| `operator` | `Operators` | `"+"` | Optional function that specifies the way items should be accumulated, or an   arithmetic operator in string form to apply |
| `initial?` | `number` | `undefined` | Initial value to accumulate from, which is yielded once at the beginning if defined |

#### Returns

`Generator`<`number`, `void`, `void`\>

- Generator of each item of `iterable`, each item accumulated from the previous values

#### Defined in

[itertools.ts:119](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/itertools.ts#L119)

___

### arrayToChunks

▸ `Const` **arrayToChunks**<`T`\>(`array`, `chunkSize?`): `T`[][]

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

`T`[][]

Generator of each chunk

#### Defined in

[array.ts:30](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/array.ts#L30)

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

[math.ts:23](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/math.ts#L23)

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

[string.ts:23](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/string.ts#L23)

___

### chain

▸ **chain**<`T`, `K`\>(...`iterables`): `Generator`<[`IterableValue`](../wiki/index.default#iterablevalue)<[`IterableValue`](../wiki/index.default#iterablevalue)<`K`\>\>, `void`, `void`\>

Chains `iterables` together into one iterable, from the first iterable until it is exhausted,
then proceeds to the next iterable, until all of the iterables are exhausted. Used for treating
consecutive sequences as a single sequence.

Based on [Python's `itertools.chain`
function](https://docs.python.org/3/library/itertools.html#itertools.chain)

**`example`**

```ts
function* generator1(): Generator<string> {
    yield "a"
    yield "b"
}

function* generator2(): Generator<number> {
    yield 1
    yield 2
    yield 3
}

Array.from(chain(generator1(), generator2())) // ["a", "b", 1, 2, 3]
Array.from(chain(generator1(), generator2(), [4, 5, 6])) // ["a", "b", 1, 2, 3, 4, 5, 6]
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `K` | extends `Iterable`<`T`\>[]`Iterable`<`T`\>[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...iterables` | `K` | Array of iterables to chain together |

#### Returns

`Generator`<[`IterableValue`](../wiki/index.default#iterablevalue)<[`IterableValue`](../wiki/index.default#iterablevalue)<`K`\>\>, `void`, `void`\>

Generator of the chained iterables

#### Defined in

[itertools.ts:83](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/itertools.ts#L83)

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

[array.ts:58](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/array.ts#L58)

___

### cycle

▸ **cycle**<`T`, `K`\>(`iterable`): `Generator`<[`IterableValue`](../wiki/index.default#iterablevalue)<`K`\>, `void`, `void`\>

Make an iterator returning elements from the iterable and saving a copy of each. When the
iterable is exhausted, return elements from the saved copy. Repeats indefinitely.

Based on [Python's `itertools.cycle`
function](https://docs.python.org/3/library/itertools.html#itertools.cycle)

**`example`**

```ts
Array.from(zip([1, 2, 3], cycle("abc"))) // [[1, "a"], [2, "b"], [3, "c"]]
Array.from(cycle([1, 2, 3])) // [1, 2, 3, 1, 2, 3, 1, 2, 3 ...(forever)]
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `K` | extends `Iterable`<`T`, `K`\>`Iterable`<`T`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `K` | Iterable to cycle through |

#### Returns

`Generator`<[`IterableValue`](../wiki/index.default#iterablevalue)<`K`\>, `void`, `void`\>

Generator of the elements of `iterable`

#### Defined in

[itertools.ts:210](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/itertools.ts#L210)

___

### filter

▸ `Const` **filter**<`T`\>(`array`, `predicate`, `maxSize?`): `T`[]

Array.filter equivalent with size limit

**`example`**

```ts
const array = [true, true, true, false, false, false, false]
filter(array, (val) => val) // [true, true, true]
filter(array, (val) => val, 2) // [true, true]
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

`T`[]

Generator of each item that isn't filtered and within the limit

#### Defined in

[array.ts:89](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/array.ts#L89)

___

### filterMap

▸ `Const` **filterMap**<`T`, `K`\>(`array`, `callbackFn`): `K`[]

Map and filter in one loop

**`example`**

```ts
const array = [true, true, true, false, false, false, false]

filterMap(array, (val, index) => ({
    shouldInclude: val,
    value: index,
})) // [0, 1, 2]

filterMap(array, (val, index) => ({
    shouldInclude: !val,
    value: index,
})) // [3, 4, 5, 6]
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

`K`[]

Generator of each item that goes through callbackFn

#### Defined in

[array.ts:152](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/array.ts#L152)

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

[math.ts:44](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/math.ts#L44)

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

[math.ts:87](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/math.ts#L87)

___

### increment

▸ **increment**(`start?`, `step?`): `Generator`<`number`, `void`, `void`\>

Make an iterator that returns evenly spaced values `step` apart starting with number `start`

Based on [Python's `itertools.count`
function](https://docs.python.org/3/library/itertools.html#itertools.count)

**`example`**

```ts
Array.from(zip([1, 2, 3], increment())) // [[1, 1], [2, 2], [3, 3]]
Array.from(increment()) // [0, 1, 2, 3, 4, ...(forever)]
Array.from(increment(10, 2)) // [10, 12, 14, 16, ...(forever)]
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `start` | `number` | `0` | Start number |
| `step` | `number` | `1` | Amount to increment |

#### Returns

`Generator`<`number`, `void`, `void`\>

Generator of evenly spaced values `step` apart starting with number `start`

#### Defined in

[itertools.ts:246](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/itertools.ts#L246)

___

### inlineTry

▸ `Const` **inlineTry**<`T`\>(`func`, `shouldKeepError`): `undefined` \| `T`

Tries to execute `func` and returns or discards any error that occurs

**`example`**

```ts
inlineTry(() => {
    throw new Error("Error!")
}) // Error: Error!
inlineTry(() => {
    throw new Error("Error!")
}, false) // undefined
inlineTry(() => 1, true) // 1
inlineTry(() => 1, false) // 1
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of data that will be returned by the callback |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | () => `T` | Callback function |
| `shouldKeepError` | ``false`` | If error should be returned |

#### Returns

`undefined` \| `T`

Return value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

#### Defined in

[try.ts:71](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/try.ts#L71)

▸ `Const` **inlineTry**<`T`\>(`func`, `shouldKeepError?`): `T` \| `Error`

Tries to execute `func` and returns or discards any error that occurs

**`example`**

```ts
inlineTry(() => {
    throw new Error("Error!")
}) // Error: Error!
inlineTry(() => {
    throw new Error("Error!")
}, false) // undefined
inlineTry(() => 1, true) // 1
inlineTry(() => 1, false) // 1
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of data that will be returned by the callback |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | () => `T` | Callback function |
| `shouldKeepError?` | ``true`` | If error should be returned |

#### Returns

`T` \| `Error`

Return value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

#### Defined in

[try.ts:71](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/try.ts#L71)

___

### inlineTryPromise

▸ `Const` **inlineTryPromise**<`T`\>(`func`, `shouldKeepError`): `Promise`<`undefined` \| `T`\>

Tries to execute and await `func` and returns or discards any error that occurs

**`example`**

```ts
await inlineTryPromise(async () => {
    await Promise.resolve()
    throw new Error("Error!")
}, true) // Error: Error!
await inlineTryPromise(async () => {
    await Promise.resolve()
    throw new Error("Error!")
}, false) // undefined
await inlineTryPromise(async () => await Promise.resolve(1), false) // 1
await inlineTryPromise(async () => await Promise.resolve(1), true) // 1
```

**`returnsreturn`** value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of data that will be returned by the callback |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | () => `Promise`<`T`\> | Callback function |
| `shouldKeepError` | ``false`` | If error should be returned |

#### Returns

`Promise`<`undefined` \| `T`\>

#### Defined in

[try.ts:152](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/try.ts#L152)

▸ `Const` **inlineTryPromise**<`T`\>(`func`, `shouldKeepError?`): `Promise`<`Error` \| `T`\>

Tries to execute and await `func` and returns or discards any error that occurs

**`example`**

```ts
await inlineTryPromise(async () => {
    await Promise.resolve()
    throw new Error("Error!")
}, true) // Error: Error!
await inlineTryPromise(async () => {
    await Promise.resolve()
    throw new Error("Error!")
}, false) // undefined
await inlineTryPromise(async () => await Promise.resolve(1), false) // 1
await inlineTryPromise(async () => await Promise.resolve(1), true) // 1
```

**`returnsreturn`** value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of data that will be returned by the callback |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | () => `Promise`<`T`\> | Callback function |
| `shouldKeepError?` | ``true`` | If error should be returned |

#### Returns

`Promise`<`Error` \| `T`\>

#### Defined in

[try.ts:152](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/try.ts#L152)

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

[deepEqual.ts:28](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/deepEqual.ts#L28)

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

[deepEqual.ts:108](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/deepEqual.ts#L108)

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

[deepEqual.ts:69](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/deepEqual.ts#L69)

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

[typeGuards.ts:62](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/typeGuards.ts#L62)

___

### isObject

▸ `Const` **isObject**(`obj`): obj is object

Check if object like (`typeof object` and not null)

**`example`**

```ts
isErrorLike({}) // True
isErrorLike(/regex/) // True
isErrorLike(new Date()) // True
isErrorLike("string") // False

// Works as a typguard
const something = {} as unknown

if (isObject(something)) {
    // No Typescript error
    console.log(something.property)
}

if (typeof something === "object" && something !== null) {
    // Property 'property' does not exist on type 'object'. ts(2339)
    console.log(something.property)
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

[typeGuards.ts:37](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/typeGuards.ts#L37)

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

[math.ts:61](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/math.ts#L61)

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

[object.ts:54](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/object.ts#L54)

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

[object.ts:24](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/object.ts#L24)

___

### repeat

▸ **repeat**<`T`\>(`item`, `times?`): `Generator`<`T`, `void`, `void`\>

Make an iterator that yields `item` over and over again. Runs indefinitely unless the `times`
argument is specified.

Based on [Pythons `itertools.repeat`
function](https://docs.python.org/3/library/itertools.html#itertools.repeat)

**`example`**

```ts
Array.from(repeat(10, 3)) // [10, 10, 10]
Array.from(zip([1, 2, 3], repeat(10))) // [[1, 10], [2, 10], [3, 10]]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | `T` | Item to repeat |
| `times?` | `number` | Number of times to repeat `item`, or `undefined` for indefinite repeat |

#### Returns

`Generator`<`T`, `void`, `void`\>

Generator of `item` until `times` is reached

#### Defined in

[itertools.ts:181](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/itertools.ts#L181)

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

[string.ts:40](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/string.ts#L40)

___

### zip

▸ **zip**<`T`, `K`\>(...`iterables`): `Generator`<[`Tuple`](../wiki/index.default#tuple)<[`IterableValue`](../wiki/index.default#iterablevalue)<`K`[`number`]\>, `K`[``"length"``]\>, `void`, `void`\>

Creates a generator of the n'th element of *each* iterable, such that `n < length of smallest iterable`

Based on [Python's `zip` function](https://docs.python.org/3/library/functions.html#zip)

**`example`**

```ts
function* generator1(): Generator<string> {
    yield "a"
    yield "b"
}

function* generator2(): Generator<number> {
    yield 1
    yield 2
    yield 3
}

Array.from(zip(generator1(), generator2())) // [["a", 1], ["b", 2]]
Array.from(zip(["a", "b"], [1, 2, 3])) // [["a", 1], ["b", 2]]
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `K` | extends `Iterable`<`T`\>[]`Iterable`<`T`\>[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...iterables` | `K` | Array of iterables to zip together |

#### Returns

`Generator`<[`Tuple`](../wiki/index.default#tuple)<[`IterableValue`](../wiki/index.default#iterablevalue)<`K`[`number`]\>, `K`[``"length"``]\>, `void`, `void`\>

Generator of the n'th element of each iterable, such that `n < length of smallest iterable`

#### Defined in

[itertools.ts:38](https://github.com/Luke-zhang-04/utils/blob/453a40e/src/itertools.ts#L38)
