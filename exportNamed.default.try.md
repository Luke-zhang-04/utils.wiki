# Namespace: try

[exportNamed](../wiki/exportNamed).[default](../wiki/exportNamed.default).try

Try-catch related utils

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [inlineTry](../wiki/exportNamed.default.try#inlinetry)
- [inlineTryPromise](../wiki/exportNamed.default.try#inlinetrypromise)

## Functions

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

[try.ts:71](https://github.com/Luke-zhang-04/utils/blob/84f431d/src/try.ts#L71)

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

[try.ts:71](https://github.com/Luke-zhang-04/utils/blob/84f431d/src/try.ts#L71)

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

[try.ts:152](https://github.com/Luke-zhang-04/utils/blob/84f431d/src/try.ts#L152)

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

[try.ts:152](https://github.com/Luke-zhang-04/utils/blob/84f431d/src/try.ts#L152)
