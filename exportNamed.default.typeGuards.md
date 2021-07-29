# Namespace: typeGuards

[exportNamed](../wiki/exportNamed).[default](../wiki/exportNamed.default).typeGuards

Typeguard related utils

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [isErrorLike](../wiki/exportNamed.default.typeGuards#iserrorlike)

## Functions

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

[typeGuards.ts:31](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/typeGuards.ts#L31)
