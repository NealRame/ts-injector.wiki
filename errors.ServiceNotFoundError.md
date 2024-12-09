# Class: ServiceNotFoundError

[errors](../wiki/errors).ServiceNotFoundError

Thrown when requested service was not found.

## Hierarchy

- `Error`

  ↳ **`ServiceNotFoundError`**

## Table of contents

### Constructors

- [constructor](../wiki/errors.ServiceNotFoundError#constructor)

### Properties

- [name](../wiki/errors.ServiceNotFoundError#name)

### Accessors

- [message](../wiki/errors.ServiceNotFoundError#message)

## Constructors

### constructor

• **new ServiceNotFoundError**(`_serviceName`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `_serviceName` | `string` |

#### Overrides

Error.constructor

#### Defined in

[src/lib/errors.ts:50](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/errors.ts#L50)

## Properties

### name

• **name**: `string` = `"ServiceNotFoundError"`

#### Overrides

Error.name

#### Defined in

[src/lib/errors.ts:45](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/errors.ts#L45)

## Accessors

### message

• `get` **message**(): `string`

#### Returns

`string`

the error message.

#### Overrides

Error.message

#### Defined in

[src/lib/errors.ts:57](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/errors.ts#L57)
