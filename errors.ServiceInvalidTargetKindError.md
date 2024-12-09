# Class: ServiceInvalidTargetKindError

[errors](../wiki/errors).ServiceInvalidTargetKindError

Thrown when target kind is invalid.

## Hierarchy

- `Error`

  ↳ **`ServiceInvalidTargetKindError`**

## Table of contents

### Constructors

- [constructor](../wiki/errors.ServiceInvalidTargetKindError#constructor)

### Properties

- [name](../wiki/errors.ServiceInvalidTargetKindError#name)

### Accessors

- [message](../wiki/errors.ServiceInvalidTargetKindError#message)

## Constructors

### constructor

• **new ServiceInvalidTargetKindError**(`message?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |

#### Inherited from

Error.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1073

• **new ServiceInvalidTargetKindError**(`message?`, `options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |
| `options?` | `ErrorOptions` |

#### Inherited from

Error.constructor

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:28

## Properties

### name

• **name**: `string` = `"ServiceInvalidTargetKindError"`

#### Overrides

Error.name

#### Defined in

[src/lib/errors.ts:31](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/errors.ts#L31)

## Accessors

### message

• `get` **message**(): `string`

#### Returns

`string`

the error message.

#### Overrides

Error.message

#### Defined in

[src/lib/errors.ts:36](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/errors.ts#L36)
