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

[errors.ts:36](https://github.com/NealRame/ts-injector/blob/f3cf096/src/lib/errors.ts#L36)

## Properties

### name

• **name**: `string` = `"ServiceNotFoundError"`

#### Overrides

Error.name

#### Defined in

[errors.ts:31](https://github.com/NealRame/ts-injector/blob/f3cf096/src/lib/errors.ts#L31)

## Accessors

### message

• `get` **message**(): `string`

#### Returns

`string`

the error message.

#### Overrides

Error.message

#### Defined in

[errors.ts:43](https://github.com/NealRame/ts-injector/blob/f3cf096/src/lib/errors.ts#L43)
