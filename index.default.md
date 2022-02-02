# Namespace: default

[index](../wiki/index).default

Utility functions

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

**`file`** exports All items directly into one namespace

## Table of contents

### References

- [Statuses](../wiki/index.default#statuses)
- [entries](../wiki/index.default#entries)
- [ifilter](../wiki/index.default#ifilter)
- [imap](../wiki/index.default#imap)
- [ireduce](../wiki/index.default#ireduce)
- [statuses](../wiki/index.default#statuses)

### Enumerations

- [Status](../wiki/index.default.Status)

### Type aliases

- [IterableValue](../wiki/index.default#iterablevalue)
- [MaybePromise](../wiki/index.default#maybepromise)
- [Tuple](../wiki/index.default#tuple)

### Variables

- [status](../wiki/index.default#status)

### Functions

- [accumulate](../wiki/index.default#accumulate)
- [arrayToChunks](../wiki/index.default#arraytochunks)
- [baseGcd](../wiki/index.default#basegcd)
- [capitalizeFirst](../wiki/index.default#capitalizefirst)
- [ceil](../wiki/index.default#ceil)
- [chain](../wiki/index.default#chain)
- [choice](../wiki/index.default#choice)
- [compress](../wiki/index.default#compress)
- [count](../wiki/index.default#count)
- [cycle](../wiki/index.default#cycle)
- [dropWhile](../wiki/index.default#dropwhile)
- [enumerate](../wiki/index.default#enumerate)
- [escapeRegex](../wiki/index.default#escaperegex)
- [filter](../wiki/index.default#filter)
- [filterMap](../wiki/index.default#filtermap)
- [floor](../wiki/index.default#floor)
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
- [islice](../wiki/index.default#islice)
- [map](../wiki/index.default#map)
- [objectEntries](../wiki/index.default#objectentries)
- [omit](../wiki/index.default#omit)
- [pick](../wiki/index.default#pick)
- [pickAll](../wiki/index.default#pickall)
- [randint](../wiki/index.default#randint)
- [reduce](../wiki/index.default#reduce)
- [repeat](../wiki/index.default#repeat)
- [round](../wiki/index.default#round)
- [runIfDefined](../wiki/index.default#runifdefined)
- [shuffle](../wiki/index.default#shuffle)
- [takeWhile](../wiki/index.default#takewhile)
- [toTitleCase](../wiki/index.default#totitlecase)
- [trunc](../wiki/index.default#trunc)
- [uniform](../wiki/index.default#uniform)
- [zip](../wiki/index.default#zip)

## References

### Statuses

Renames and exports: [Status](../wiki/index.default.Status)

___

### entries

Renames and exports: [objectEntries](../wiki/index.default#objectentries)

___

### ifilter

Renames and exports: [filter](../wiki/index.default#filter)

___

### imap

Renames and exports: [map](../wiki/index.default#map)

___

### ireduce

Renames and exports: [reduce](../wiki/index.default#reduce)

___

### statuses

Renames and exports: [status](../wiki/index.default#status)

## Type aliases

### IterableValue

Ƭ **IterableValue**<`T`\>: `Exclude`<`ReturnType`<`ReturnType`<`T`[typeof `Symbol.iterator`]\>[``"next"``]\>, `IteratorReturnResult`<`any`\>\>[``"value"``]

Extracts the value of an iterable

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Iterable`<`any`\> | Iterable to extract value frome |

#### Defined in

[types.ts:28](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/types.ts#L28)

___

### MaybePromise

Ƭ **MaybePromise**<`T`\>: `Promise`<`T`\> \| `T`

Takes type param `T` and creates a type that's either `Promise<T>` or `T`

**`example`**

```ts
const myVar: MaybePromise<number> = 3
const myVar: MaybePromise<number> = Promise.resolve(3)
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type that may be a promise |

#### Defined in

[types.ts:45](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/types.ts#L45)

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

[types.ts:13](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/types.ts#L13)

## Variables

### status

• `Const` **status**: `Object`

## Hypertext Transfer Protocol (HTTP) response status codes

HTTP response status codes indicate whether a specific HTTP request has been successfully
completed. Responses are grouped in five classes:

1. Informational responses (100–199)
2. Successful responses (200–299)
3. Redirects (300–399)
4. Client errors (400–499)
5. Server errors (500–599)

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

#### Type declaration

| Name | Type |
| :------ | :------ |
| `100` | ``"continue"`` |
| `101` | ``"switchingProtocols"`` |
| `102` | ``"processing"`` |
| `103` | ``"earlyHints"`` |
| `200` | ``"ok"`` |
| `201` | ``"created"`` |
| `202` | ``"accepted"`` |
| `203` | ``"nonAuthoritativeInformation"`` |
| `204` | ``"noContent"`` |
| `205` | ``"resetContent"`` |
| `206` | ``"partialContent"`` |
| `207` | ``"multiStatus"`` |
| `208` | ``"alreadyReported"`` |
| `226` | ``"imUsed"`` |
| `300` | ``"multipleChoices"`` |
| `301` | ``"movedPermanently"`` |
| `302` | ``"found"`` |
| `303` | ``"seeOther"`` |
| `304` | ``"notModified"`` |
| `305` | ``"useProxy"`` |
| `306` | ``"switchProxy"`` |
| `307` | ``"temporaryRedirect"`` |
| `308` | ``"permanentRedirect"`` |
| `400` | ``"badRequest"`` |
| `401` | ``"unauthorized"`` |
| `402` | ``"paymentRequired"`` |
| `403` | ``"forbidden"`` |
| `404` | ``"notFound"`` |
| `405` | ``"methodNotAllowed"`` |
| `406` | ``"notAcceptable"`` |
| `407` | ``"proxyAuthenticationRequired"`` |
| `408` | ``"requestTimeout"`` |
| `409` | ``"conflict"`` |
| `410` | ``"gone"`` |
| `411` | ``"lengthRequired"`` |
| `412` | ``"preconditionFailed"`` |
| `413` | ``"payloadTooLarge"`` |
| `414` | ``"uriTooLong"`` |
| `415` | ``"unsupportedMediaType"`` |
| `416` | ``"rangeNotSatisfiable"`` |
| `417` | ``"expectationFailed"`` |
| `418` | ``"imATeapot"`` |
| `421` | ``"misdirectedRequest"`` |
| `422` | ``"unprocessableEntity"`` |
| `423` | ``"locked"`` |
| `424` | ``"failedDependency"`` |
| `426` | ``"upgradeRequired"`` |
| `428` | ``"preconditionRequired"`` |
| `429` | ``"tooManyRequests"`` |
| `431` | ``"requestHeaderFieldsTooLarge"`` |
| `451` | ``"unavailableForLegalReasons"`` |
| `500` | ``"internalServerError"`` |
| `501` | ``"notImplemented"`` |
| `502` | ``"badGateway"`` |
| `503` | ``"serviceUnavailable"`` |
| `504` | ``"gatewayTimeout"`` |
| `505` | ``"httpVersionNotSupported"`` |
| `506` | ``"variantAlsoNegotiates"`` |
| `507` | ``"insufficientStorage"`` |
| `508` | ``"loopDetected"`` |
| `510` | ``"notExtended"`` |
| `511` | ``"networkAuthenticationRequired"`` |
| `accepted` | ``202`` |
| `alreadyReported` | ``208`` |
| `badGateway` | ``502`` |
| `badRequest` | ``400`` |
| `conflict` | ``409`` |
| `continue` | ``100`` |
| `created` | ``201`` |
| `earlyHints` | ``103`` |
| `expectationFailed` | ``417`` |
| `failedDependency` | ``424`` |
| `forbidden` | ``403`` |
| `found` | ``302`` |
| `gatewayTimeout` | ``504`` |
| `gone` | ``410`` |
| `httpVersionNotSupported` | ``505`` |
| `imATeapot` | ``418`` |
| `imUsed` | ``226`` |
| `insufficientStorage` | ``507`` |
| `internalError` | ``500`` |
| `internalServerError` | ``500`` |
| `lengthRequired` | ``411`` |
| `locked` | ``423`` |
| `loopDetected` | ``508`` |
| `methodNotAllowed` | ``405`` |
| `misdirectedRequest` | ``421`` |
| `movedPermanently` | ``301`` |
| `multiStatus` | ``207`` |
| `multipleChoices` | ``300`` |
| `networkAuthenticationRequired` | ``511`` |
| `noContent` | ``204`` |
| `nonAuthoritativeInformation` | ``203`` |
| `notAcceptable` | ``406`` |
| `notExtended` | ``510`` |
| `notFound` | ``404`` |
| `notImplemented` | ``501`` |
| `notModified` | ``304`` |
| `ok` | ``200`` |
| `partialContent` | ``206`` |
| `payloadTooLarge` | ``413`` |
| `paymentRequired` | ``402`` |
| `permanentRedirect` | ``308`` |
| `preconditionFailed` | ``412`` |
| `preconditionRequired` | ``428`` |
| `processing` | ``102`` |
| `proxyAuthenticationRequired` | ``407`` |
| `rangeNotSatisfiable` | ``416`` |
| `requestHeaderFieldsTooLarge` | ``431`` |
| `requestTimeout` | ``408`` |
| `resetContent` | ``205`` |
| `seeOther` | ``303`` |
| `serviceUnavailable` | ``503`` |
| `switchProxy` | ``306`` |
| `switchingProtocols` | ``101`` |
| `temporaryRedirect` | ``307`` |
| `tooManyRequests` | ``429`` |
| `unauthorized` | ``401`` |
| `unavailableForLegalReasons` | ``451`` |
| `unprocessableEntity` | ``422`` |
| `unsupportedMediaType` | ``415`` |
| `upgradeRequired` | ``426`` |
| `uriTooLong` | ``414`` |
| `useProxy` | ``305`` |
| `variantAlsoNegotiates` | ``506`` |

#### Defined in

[http.ts:1034](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/http.ts#L1034)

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

[itertools.ts:129](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L129)

___

### arrayToChunks

▸ `Const` **arrayToChunks**<`T`\>(`array`, `chunkSize?`): `T`[][]

Splits an array into chunks

**`example`**

```ts
arrayToChunks([1, 2, 3, 4, 5, 5]) // [[1, 2, 3], [4, 5, 6]]
arrayToChunks([1, 2, 3, 4, 5, 5], 2) // [[1, 2], [3, 4], [5, 6]]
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

Array of each chunk in the form of arrays

#### Defined in

[array.ts:32](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/array.ts#L32)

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
| `second` | `number` | Second number to get GCD for |

#### Returns

`number`

Gcd of first and second

#### Defined in

[math.ts:23](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/math.ts#L23)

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

[string.ts:23](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/string.ts#L23)

___

### ceil

▸ `Const` **ceil**(`num`, `precision?`): `number`

Ceils `num` to `n` decimal place

**`example`**

```ts
ceil(123.456, 2) // 123.46
ceil(123.456, 1) // 123.5
ceil(123.456, -2) // 100
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | Number to ceil |
| `precision` | `number` | `0` | Decimal place to ceil to |

#### Returns

`number`

Ceiled number

#### Defined in

[math.ts:170](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/math.ts#L170)

___

### chain

▸ **chain**<`T`, `K`\>(...`iterables`): `Generator`<[`IterableValue`](../wiki/index.default#iterablevalue)<[`IterableValue`](../wiki/index.default#iterablevalue)<`K`\>\>, `void`, `void`\>

Chains `iterables` together into one iterable, from the first iterable until it is exhausted,
then proceeds to the next iterable, until all of the iterables are exhausted.

**`remarks`**
Used for treating consecutive sequences as a single sequence.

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

[itertools.ts:93](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L93)

___

### choice

▸ `Const` **choice**<`T`\>(`arr`): `T`

Return a random element from the non-empty array `arr`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `arr` | `T`[] | Array to pick items from |

#### Returns

`T`

Random item chosen from arr

#### Defined in

[random.ts:38](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/random.ts#L38)

___

### compress

▸ **compress**<`T`\>(`data`, `selectors`): `Generator`<`T`, `void`, `void`\>

Make an iterator that filters elements from `data` returning only those that have a
corresponding element in `selectors` that is truthy. Stops when either the `data` or `selectors`
iterables has been exhausted.

Based on [Pythons `itertools.compress`
function](https://docs.python.org/3/library/itertools.html#itertools.compress)

**`example`**

```ts
Array.from(compress("abcdef", [1, 0, 1, 0, 1, 1])) // ["a", "c", "e", "f"]
Array.from(compress([1, 2, 3, 4, 5, 6], [true, false, true, false])) // [1, 3]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Iterable`<`T`\> | Iterable data to "compress" |
| `selectors` | `Iterable`<`unknown`\> | Selectors which dictate if a value of `data` should be included |

#### Returns

`Generator`<`T`, `void`, `void`\>

#### Defined in

[itertools.ts:286](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L286)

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
| `max?` | `number` | Max number of items to count |

#### Returns

`number`

Number of counted items

#### Defined in

[array.ts:60](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/array.ts#L60)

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

[itertools.ts:220](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L220)

___

### dropWhile

▸ **dropWhile**<`T`\>(`iterable`, `predicate`): `Generator`<`T`\>

Make an iterator that drops elements from `iterable` as long as the predicate is `true`;
afterwards, returns every element

Based on [Python's `itertools.dropwhile`
function](https://docs.python.org/3/library/itertools.html#itertools.dropwhile)

**`remarks`**
The iterator does not produce *any* output until the predicate first becomes false, so it may
have a lengthy start-up time.

**`example`**

```ts
Array.from(dropWhile([1, 4, 6, 4, 1], (val) => val < 5)) // [6, 4, 1]
Array.from(dropWhile("abcdefg", (val) => val !== "d")) // ["d", "e", "f", "g"]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable to get and drop items from |
| `predicate` | (`val`: `T`) => `boolean` | Function that determines from which values to include |

#### Returns

`Generator`<`T`\>

Generator of each item after the predicate is fulfulled

#### Defined in

[itertools.ts:318](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L318)

___

### enumerate

▸ `Const` **enumerate**<`T`\>(`iterable`, `start?`): `Iterable`<[index: number, value: T]\>

Array.entries equivalent with support for iterables

Based on [Python's enumerate](https://docs.python.org/3/library/functions.html#enumerate)

**`example`**

```ts
const seasons = ["Spring", "Summer", "Fall", "Winter"]

Array.from(enumerate(seasons)) // [[0, 'Spring'], [1, 'Summer'], [2, 'Fall'], [3, 'Winter']]
Array.from(enumerate(seasons, 1)) // [[1, 'Spring'], [2, 'Summer'], [3, 'Fall'], [4, 'Winter']]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | `undefined` | Iterable to enumerate |
| `start` | `number` | `0` | - |

#### Returns

`Iterable`<[index: number, value: T]\>

Iterable with a tuple containing the index and value of the iterable item

#### Defined in

[itertools.ts:384](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L384)

___

### escapeRegex

▸ `Const` **escapeRegex**(`str`): `string`

Escapes string for use in regular expressions

**`example`**

```ts
const string = "**string**"

new RegExp(string) // Uncaught SyntaxError: Invalid regular expression: /**string**​/: Nothing to repeat

new RegExp(escapeRegex(string)) // OK
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | String to escape regex characters |

#### Returns

`string`

String with values escaped for regex

#### Defined in

[regex.ts:27](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/regex.ts#L27)

___

### filter

▸ **filter**<`T`\>(`iterable`, `predicate`, `maxSize?`): `Generator`<`T`, `void`, `void`\>

Array.filter equivalent with size limit and support for iterables

**`example`**

```ts
const array = [true, true, true, false, false, false, false]
Array.from(filter(array, (val) => val)) // [true, true, true]
Array.from(filter(array, (val) => val, 2)) // [true, true]
Array.from(filter("abcdefg", (val) => val !== "a", 3)) // ["b", "c", "d"]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable to filter |
| `predicate` | (`value`: `T`, `index`: `number`) => `unknown` | Function to determine if item is filtered out or not |
| `maxSize` | `number` | Max number of items in filter; stop after this number is reached |

#### Returns

`Generator`<`T`, `void`, `void`\>

Generator of each item that isn't filtered and within the limit

#### Defined in

[itertools.ts:407](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L407)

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

Array of each item that goes through callbackFn

#### Defined in

[array.ts:116](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/array.ts#L116)

___

### floor

▸ `Const` **floor**(`num`, `precision?`): `number`

Floors `num` to `n` decimal place

**`example`**

```ts
floor(123.456, 2) // 123.45
floor(123.456, 1) // 123.4
floor(123.456, -2) // 100
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | Number to floor |
| `precision` | `number` | `0` | Decimal place to floor to |

#### Returns

`number`

Floored number

#### Defined in

[math.ts:152](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/math.ts#L152)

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

[math.ts:44](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/math.ts#L44)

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

[math.ts:87](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/math.ts#L87)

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

[itertools.ts:256](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L256)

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

[try.ts:71](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/try.ts#L71)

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

[try.ts:71](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/try.ts#L71)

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

Return value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

#### Defined in

[try.ts:152](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/try.ts#L152)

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

Return value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

#### Defined in

[try.ts:152](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/try.ts#L152)

___

### isEqual

▸ `Const` **isEqual**(`val1`, `val2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if val1 and val2 are equal. Works like lodash isEqual, and is just as fast.

**`remarks`**
BEFORE YOU USE THIS: think to yourself, "Do I need this?" If there's another way, it's problably
faster. Deep equality checking is a very costly operation and should be used sparingly

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `val1` | `unknown` | Value to check for equality |
| `val2` | `unknown` | Value to compare against val1 |
| `maxDepth?` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two   values are simply compared with `===`. If undefined, it will be treated as `Infinity`. It may   be a good idea to set this value to prevent a catastrophe. |
| `maxLength?` | `number` | Max length of an array to crawl. If max length is reached, two arrays will   simply be compared with `===`. If undefined, it will be treated as `Infinity`. It may be a   good idea to set this value to prevent a catastrophe. |

#### Returns

`boolean`

If val1 is deeply equal to val2

#### Defined in

[deepEqual.ts:28](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/deepEqual.ts#L28)

___

### isEqualArray

▸ `Const` **isEqualArray**(`obj1`, `obj2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if arr1 and arr2 are equal, given that they are both arrays

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj1` | `unknown`[] | - |
| `obj2` | `unknown`[] | - |
| `maxDepth?` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two   values are simply compared with `===`. If undefined, it will be treated as `Infinity`. It may   be a good idea to set this value to prevent a catastrophe. |
| `maxLength?` | `number` | Max length of an array to crawl. If max length is reached, two arrays will   simply be compared with `===`. If undefined, it will be treated as `Infinity`. It may be a   good idea to set this value to prevent a catastrophe. |

#### Returns

`boolean`

If arr1 is deeply equal to arr2

#### Defined in

[deepEqual.ts:113](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/deepEqual.ts#L113)

___

### isEqualObject

▸ `Const` **isEqualObject**(`obj1`, `obj2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if obj1 and obj2 are equal, given that they are both arrays

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj1` | `object` | Object to check for equality |
| `obj2` | `object` | Object to compare against val1 |
| `maxDepth?` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two   values are simply compared with `===`. If undefined, it will be treated as `Infinity`. It may   be a good idea to set this value to prevent a catastrophe. |
| `maxLength?` | `number` | Max length of an array to crawl. If max length is reached, two arrays will   simply be compared with `===`. If undefined, it will be treated as `Infinity`. It may be a   good idea to set this value to prevent a catastrophe. |

#### Returns

`boolean`

If obj1 is deeply equal to obj2

#### Defined in

[deepEqual.ts:69](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/deepEqual.ts#L69)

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

[typeGuards.ts:62](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/typeGuards.ts#L62)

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

[typeGuards.ts:37](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/typeGuards.ts#L37)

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

[math.ts:61](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/math.ts#L61)

___

### islice

▸ **islice**<`T`\>(`iterable`): `Generator`<`T`, `void`, `void`\>

Make an iterator that returns all the elements from `iterable` consecutively

Based on [Python's `itertools.islice`
function](https://docs.python.org/3/library/itertools.html#itertools.islice)

**`example`**

```ts
Array.from(islice("abcdefg")) // ["a", "b", "c", "d", "e", "f", "g"]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable to get elements from |

#### Returns

`Generator`<`T`, `void`, `void`\>

Generator of each element of iterable

#### Defined in

[itertools.ts:529](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L529)

▸ **islice**<`T`\>(`iterable`, `end`): `Generator`<`T`, `void`, `void`\>

Make an iterator that returns the elements from `iterable` consecutively, from 0 - `end`

**`remarks`**
Sliced iterable is non-inclusive of `end`, where `end` is a non-negative number

Based on [Python's `itertools.islice`
function](https://docs.python.org/3/library/itertools.html#itertools.islice)

**`example`**

```ts
Array.from(islice("abcdefg", 2)) // ["a", "b"]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable to get elements from |
| `end` | `number` | The index at which to stop slicing the iterable, non-inclusive |

#### Returns

`Generator`<`T`, `void`, `void`\>

Generator of the elements from `iterable` sliced from 0 to `end`

#### Defined in

[itertools.ts:550](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L550)

▸ **islice**<`T`\>(`iterable`, `start`, `end`): `Generator`<`T`, `void`, `void`\>

Make an iterator that returns the elements from `iterable` consecutively, from `start` - `end`,

**`remarks`**
Slice is non-inclusive of `end`, where `start` and `end` are non-negative numbers. If `end` is
null, slice from `start` to the end of the iterator

Based on [Python's `itertools.islice`
function](https://docs.python.org/3/library/itertools.html#itertools.islice)

**`example`**

```ts
Array.from(islice("abcdefg", 2, 4)) // ["c", "d"]
Array.from(islice("abcdefg", 2, null)) // ["c", "d", "e", "f", "g"]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable to get elements from |
| `start` | `number` | The index at which to start slicing the iterable |
| `end` | `number` \| ``null`` | The index at which to stop slicing the iterable, non-inclusive |

#### Returns

`Generator`<`T`, `void`, `void`\>

Generator of the elements from `iterable` sliced from 0 to `end`

#### Defined in

[itertools.ts:574](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L574)

▸ **islice**<`T`\>(`iterable`, `start`, `end`, `step`): `Generator`<`T`, `void`, `void`\>

Make an iterator that returns the elements from `iterable` for every `step`th element, from
`start` - `end`

**`remarks`**
Slice is non-inclusive of `end`, where `start`, `end`, and `step` are non-negative numbers. If
`end` is null, slice from `start` to the end of the iterator

Based on [Python's `itertools.islice`
function](https://docs.python.org/3/library/itertools.html#itertools.islice)

**`example`**

```ts
Array.from(islice("abcdefg", 0, null, 2)) // ["a", "c", "e", "g"]
Array.from(islice("abcdefg", 0, 4, 2)) // ["a", "c"]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable to get elements from |
| `start` | `number` | The index at which to start slicing the iterable |
| `end` | `number` \| ``null`` | The index at which to stop slicing the iterable, non-inclusive |
| `step` | `number` | The increment at which to slice items |

#### Returns

`Generator`<`T`, `void`, `void`\>

Generator of the elements from `iterable` sliced from 0 to `end`

#### Defined in

[itertools.ts:604](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L604)

___

### map

▸ **map**<`T`, `K`\>(`iterable`, `transformer`): `Generator`<`K`, `void`, `void`\>

Array.map equivalent with support for iterables

**`example`**

```ts
const array = [1, 2, 3, 4, 5, 6]
Array.from(map(array, (val) => val % 2 === 0)) // [false, true, false, true, false, true]
Array.from(map(array, (val) => val - 1)) // [0, 1, 2, 3, 4, 5]
Array.from(map("abc", (val: string) => val + "a")) // ["aa", "ba", "ca"]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |
| `K` | Type of the transformer function's return |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable with items to map |
| `transformer` | (`val`: `T`, `index`: `number`) => `K` | Function to transform each item in iterable |

#### Returns

`Generator`<`K`, `void`, `void`\>

Generator of each item, passed through the `transformer` function

#### Defined in

[itertools.ts:448](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L448)

___

### objectEntries

▸ **objectEntries**<`T`\>(`obj`): `Generator`<{ [K in keyof T]: [K, T[K]]}[keyof `T`], `void`, `void`\>

Better `Object.entries`, which is faster, returns an iterator instead of an array, and is typed better

**`example`**

```ts
Array.from(objectEntries({a: 1, b: 2})) // [["a", 1], ["b", 2]]
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Object` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `T` | Object to get entries for |

#### Returns

`Generator`<{ [K in keyof T]: [K, T[K]]}[keyof `T`], `void`, `void`\>

Generator producing the key and value of each item

#### Defined in

[object.ts:109](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/object.ts#L109)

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

[object.ts:82](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/object.ts#L82)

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

[object.ts:24](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/object.ts#L24)

___

### pickAll

▸ `Const` **pickAll**<`T`, `K`\>(`obj`, ...`keys`): `Pick`<`T`, `K`[`number`]\>

Picks values from an object and creates a new object, and picks undefined properties as well

**`example`**

```ts
pick({a: 1, b: 2, c: 3}, "a", "b") // {a: 1, b: 2, d: undefined}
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

[object.ts:54](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/object.ts#L54)

___

### randint

▸ `Const` **randint**(`min`, `max`): `number`

Generates a pseudo-random integer N, such that `min <= N < max`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | `number` | Smallest random integer possible |
| `max` | `number` | Largest random integer possible, non-inclusive |

#### Returns

`number`

Random integer between `min` and `max`

#### Defined in

[random.ts:16](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/random.ts#L16)

___

### reduce

▸ `Const` **reduce**<`T`\>(`iterable`, `reducer`, `defaultValue?`): `T`

Array.reduce equivalent with support for iterables

**`example`**

```ts
const array = [1, 2, 3, 4, 5, 6]
reduce([], (val: number) => val + 1) // Uncaught TypeError: Reduce of empty array with no initial value
reduce(array, (prev, current) => prev + current) // 15
reduce(array, (prev, current) => prev + current, 10) // 25
reduce("abcdef", (prev, current) => (current === "c" ? prev : prev + current)) // "abdef"
```

**`typeparam`** Type of the transformer function's return

**`throws`** TypeError - if an empty array is given with no initial value

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable with items to map |
| `reducer` | (`accumulated`: `T`, `currentValue`: `T`, `index`: `number`) => `T` | - |
| `defaultValue?` | `T` | - |

#### Returns

`T`

Generator of each item, passed through the `transformer` function

#### Defined in

[itertools.ts:481](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L481)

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

[itertools.ts:191](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L191)

___

### round

▸ `Const` **round**(`num`, `precision?`): `number`

Round `num` to `n` decimal place

**`example`**

```ts
round(123.456, 2) // 123.46
round(123.456, 1) // 123.5
round(123.456, -2) // 100
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | Number to round |
| `precision` | `number` | `0` | Decimal place to round to |

#### Returns

`number`

Rounded number

#### Defined in

[math.ts:134](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/math.ts#L134)

___

### runIfDefined

▸ `Const` **runIfDefined**<`T`, `R`\>(`value`, `func`): `undefined` \| `R`

Passes `value` into `func` if defined, otherwise skips it

**`example`**

```ts
let myValue: string | undefined = undefined

runIfDefined(myValue, myFunc) // No-op
// Same as
// myValue === undefined ? undefined : myFunc(myValue)

myValue = "string"

runIfDefined(myValue, myFunc) // Runs myFunc with myValue
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Parameter type |
| `R` | Function return type |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `undefined` \| `T` | Value to pass into function |
| `func` | (`param`: `T`) => `R` | Function to call if value is defined |

#### Returns

`undefined` \| `R`

Undefined if `value` is undefined, else function result

#### Defined in

[functions.ts:32](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/functions.ts#L32)

___

### shuffle

▸ `Const` **shuffle**<`T`\>(`array`, `cycles?`): `T`[]

Shuffles an array in-place and returns the array

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `array` | `T`[] | `undefined` | Array to shuffle |
| `cycles` | `number` | `1` | Number of shuffle cycles to go through |

#### Returns

`T`[]

Reference to array

#### Defined in

[array.ts:140](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/array.ts#L140)

___

### takeWhile

▸ **takeWhile**<`T`\>(`iterable`, `predicate`): `Generator`<`T`\>

Make an iterator that returns elements from `iterable` as long as the predicate is `true`, and
stops after it returns `false`

Based on [Python's `itertools.takewhile`
function](https://docs.python.org/3/library/itertools.html#itertools.takewhile)

**`example`**

```ts
Array.from(takeWhile([1, 4, 6, 4, 1], (val) => val < 5)) // [1, 4]
Array.from(takeWhile("abcdefg", (val) => val !== "d")) // ["a", "b", "c"]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | Iterable to get and take items from |
| `predicate` | (`val`: `T`) => `boolean` | Function that determines from which values to include |

#### Returns

`Generator`<`T`\>

Generator of each item until `predicate` returns `false`

#### Defined in

[itertools.ts:353](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L353)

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

[string.ts:40](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/string.ts#L40)

___

### trunc

▸ `Const` **trunc**(`num`, `precision?`): `number`

Truncate `num` to `n` decimal place

**`example`**

```ts
trunc(123.456, 2) // 123.46
trunc(123.456, 1) // 123.5
trunc(123.456, -2) // 100
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | Number to truncate |
| `precision` | `number` | `0` | Decimal place to truncate to |

#### Returns

`number`

Truncated number

#### Defined in

[math.ts:188](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/math.ts#L188)

___

### uniform

▸ `Const` **uniform**(`min`, `max`): `number`

Generates a pseudo-random floating point number N, such that `min <= N < max`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | `number` | Smallest random integer possible |
| `max` | `number` | Largest random integer possible, non-inclusive |

#### Returns

`number`

Random floating point number between `min` and `max`

#### Defined in

[random.ts:30](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/random.ts#L30)

___

### zip

▸ **zip**<`T`\>(...`iterables`): `Generator`<`GetIteratorTupleValues`<`T`\>, `void`, `void`\>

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
| `T` | extends `Iterable`<`unknown`\>[]`Iterable`<`unknown`\>[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...iterables` | `T` | Array of iterables to zip together |

#### Returns

`Generator`<`GetIteratorTupleValues`<`T`\>, `void`, `void`\>

Generator of the n'th element of each iterable, such that `n < length of smallest iterable`

#### Defined in

[itertools.ts:47](https://github.com/Luke-zhang-04/utils/blob/85b9407/src/itertools.ts#L47)
