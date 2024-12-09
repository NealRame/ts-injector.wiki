# Class: Container

[container](../wiki/container).Container

## Table of contents

### Constructors

- [constructor](../wiki/container.Container#constructor)

### Methods

- [alias](../wiki/container.Container#alias)
- [get](../wiki/container.Container#get)
- [has](../wiki/container.Container#has)
- [inject](../wiki/container.Container#inject)
- [remove](../wiki/container.Container#remove)
- [service](../wiki/container.Container#service)
- [set](../wiki/container.Container#set)

## Constructors

### constructor

• **new Container**()

## Methods

### alias

▸ **alias**<`T`\>(`token`, `service`): [`Container`](../wiki/container.Container)

Register an alias for a service with the container.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `token` | [`Token`](../wiki/token.Token)<`T`\> |  |
| `service` | [`TConstructor`](../wiki/types#tconstructor)<`T`\> | the service to alias with the token. |

#### Returns

[`Container`](../wiki/container.Container)

this container.

#### Defined in

[src/lib/container.ts:224](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/container.ts#L224)

___

### get

▸ **get**<`T`\>(`id`, `fallback?`): `T`

Get a value from the container.

**`Throws`**

**`Throws`**

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | [`TServiceIdentifier`](../wiki/types#tserviceidentifier)<`T`\> | a service identifier. |
| `fallback?` | `T` | a fallback value. |

#### Returns

`T`

#### Defined in

[src/lib/container.ts:187](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/container.ts#L187)

___

### has

▸ **has**(`id`): `boolean`

Check if the containers knows about the given alias or service.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | [`TServiceIdentifier`](../wiki/types#tserviceidentifier) | a Token or a Class. |

#### Returns

`boolean`

true if the container knows about the given alias or service.

#### Defined in

[src/lib/container.ts:172](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/container.ts#L172)

___

### inject

▸ **inject**<`U`\>(`service`, `fallback?`): <T\>(`target`: `undefined`, `context`: `ClassFieldDecoratorContext`<`T`, `U`\>) => () => `U`

Register a field to be injected with a service.

**`Example`**

```ts
const container = new Container()
@container.service()
class ServiceA {}

@container.service()
class ServiceB {
   @container.inject(ServiceA)
   private _serviceA!: ServiceA
}
```

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `service` | [`TServiceIdentifier`](../wiki/types#tserviceidentifier)<`U`\> | Service identifier. |
| `fallback?` | `U` | Fallback value if the service is not found. |

#### Returns

`fn`

a class field decorator.

▸ <`T`\>(`target`, `context`): () => `U`

##### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `object` |

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `undefined` |
| `context` | `ClassFieldDecoratorContext`<`T`, `U`\> |

##### Returns

`fn`

▸ (): `U`

##### Returns

`U`

#### Defined in

[src/lib/container.ts:155](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/container.ts#L155)

___

### remove

▸ **remove**(`token`): [`Container`](../wiki/container.Container)

Remove a service alias or a value from the container.

#### Parameters

| Name | Type |
| :------ | :------ |
| `token` | [`Token`](../wiki/token.Token)<`unknown`\> |

#### Returns

[`Container`](../wiki/container.Container)

this container.

#### Defined in

[src/lib/container.ts:251](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/container.ts#L251)

___

### service

▸ **service**<`T`\>(`option?`): (`target`: [`TConstructor`](../wiki/types#tconstructor)<`T`\>, `context`: `ClassDecoratorContext`<[`TConstructor`](../wiki/types#tconstructor)<`T`\>\>) => [`TConstructor`](../wiki/types#tconstructor)<`T`\>

Register a service with the container.

**`See`**

[TServiceOption](../wiki/types#tserviceoption) for more information.

**`Example`**

Register a service with the container.
```ts
const container = new Container()
@container.service()
class Foo {}
```

**`Example`**

Register a service with the container as a singleton.
```ts
const container = new Container()
@container.service({
   lifecycle: ServiceLifecycle.Singleton,
})
class Foo {}
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `option?` | [`TServiceOption`](../wiki/types#tserviceoption)<`T`\> |

#### Returns

`fn`

a class decorator.

▸ (`target`, `context`): [`TConstructor`](../wiki/types#tconstructor)<`T`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`TConstructor`](../wiki/types#tconstructor)<`T`\> |
| `context` | `ClassDecoratorContext`<[`TConstructor`](../wiki/types#tconstructor)<`T`\>\> |

##### Returns

[`TConstructor`](../wiki/types#tconstructor)<`T`\>

#### Defined in

[src/lib/container.ts:113](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/container.ts#L113)

___

### set

▸ **set**<`T`\>(`token`, `value`): [`Container`](../wiki/container.Container)

Register a value with the container.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `token` | [`Token`](../wiki/token.Token)<`T`\> |  |
| `value` | `T` | the value to assign to the token. |

#### Returns

[`Container`](../wiki/container.Container)

this container.

#### Defined in

[src/lib/container.ts:238](https://github.com/NealRame/ts-injector/blob/f322b0b/src/lib/container.ts#L238)
