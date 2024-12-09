# Class: AliasOrValueUndefined

[errors](../wiki/errors).AliasOrValueUndefined

Thrown when requested alias or value was not found.

## Hierarchy

- `Error`

  ↳ **`AliasOrValueUndefined`**

## Table of contents

### Constructors

- [constructor](../wiki/errors.AliasOrValueUndefined#constructor)

### Properties

- [name](../wiki/errors.AliasOrValueUndefined#name)

### Accessors

- [message](../wiki/errors.AliasOrValueUndefined#message)

## Constructors

### constructor

• **new AliasOrValueUndefined**(`_token`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `_token` | `symbol` \| [`Token`](../wiki/token.Token)<`unknown`\> |

#### Overrides

Error.constructor

#### Defined in

[src/lib/errors.ts:14](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/errors.ts#L14)

## Properties

### name

• **name**: `string` = `"ServiceAliasOrValueUndefined"`

#### Overrides

Error.name

#### Defined in

[src/lib/errors.ts:9](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/errors.ts#L9)

## Accessors

### message

• `get` **message**(): `string`

#### Returns

`string`

the error message.

#### Overrides

Error.message

#### Defined in

[src/lib/errors.ts:21](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/errors.ts#L21)
