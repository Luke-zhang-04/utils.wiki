# Namespace: math

[exportNamed](../wiki/exportNamed).[default](../wiki/exportNamed.default).math

Math related utils

**`license`** 0BSD

**`author`** Luke Zhang (https://luke-zhang-04.github.io)

## Table of contents

### Functions

- [baseGcd](../wiki/exportNamed.default.math#basegcd)
- [gcd](../wiki/exportNamed.default.math#gcd)
- [getPrimesUpTo](../wiki/exportNamed.default.math#getprimesupto)
- [isPrime](../wiki/exportNamed.default.math#isprime)

## Functions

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

[math.ts:23](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/math.ts#L23)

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

[math.ts:44](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/math.ts#L44)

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

[math.ts:87](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/math.ts#L87)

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

[math.ts:61](https://github.com/Luke-zhang-04/utils/blob/5e31d83/src/math.ts#L61)
