# Namespace: object

[exportNamed](../wiki/exportNamed).[default](../wiki/exportNamed.default).object

Object related utils

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [omit](../wiki/exportNamed.default.object#omit)
- [pick](../wiki/exportNamed.default.object#pick)

## Functions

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

[object.ts:54](https://github.com/Luke-zhang-04/utils/blob/242146e/src/object.ts#L54)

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

[object.ts:24](https://github.com/Luke-zhang-04/utils/blob/242146e/src/object.ts#L24)
