# Namespace: string

[exportNamed](../wiki/exportNamed).[default](../wiki/exportNamed.default).string

String related utils

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [capitalizeFirst](../wiki/exportNamed.default.string#capitalizefirst)
- [toTitleCase](../wiki/exportNamed.default.string#totitlecase)

## Functions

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

[string.ts:23](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/string.ts#L23)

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

[string.ts:40](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/string.ts#L40)
