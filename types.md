# Module: types

## Table of contents

### Type Aliases

- [TConstructor](../wiki/types#tconstructor)
- [TServiceIdentifier](../wiki/types#tserviceidentifier)
- [TServiceOption](../wiki/types#tserviceoption)

## Type Aliases

### TConstructor

Ƭ **TConstructor**<`T`\>: (...`args`: `any`[]) => `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

#### Type declaration

• (`...args`)

Constructor type.

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Defined in

[src/lib/types.ts:15](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/types.ts#L15)

___

### TServiceIdentifier

Ƭ **TServiceIdentifier**<`T`\>: [`TConstructor`](../wiki/types#tconstructor)<`T`\> \| [`Token`](../wiki/token.Token)<`T`\> \| `symbol`

Service identifier.
It can be a class, a function or a symbol.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

#### Defined in

[src/lib/types.ts:21](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/types.ts#L21)

___

### TServiceOption

Ƭ **TServiceOption**<`T`\>: `Object`

Service option.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `alias?` | [`Token`](../wiki/token.Token)<`T`\> |  |
| `factoryClass?` | [`TConstructor`](../wiki/types#tconstructor) | Service factory class. |
| `factoryFunction?` | `CallableFunction` | Service factory function. |
| `lifecycle?` | [`ServiceLifecycle`](../wiki/constants.ServiceLifecycle) | Service lifecycle. **`Default`** ```ts ServiceLifecycle.Transient ``` |

#### Defined in

[src/lib/types.ts:26](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/types.ts#L26)
