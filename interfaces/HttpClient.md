[igottp](../README.md) / [Exports](../modules.md) / HttpClient

# Interface: HttpClient

The interface for a http client

## Table of contents

### Methods

- [delete](HttpClient.md#delete)
- [get](HttpClient.md#get)
- [patch](HttpClient.md#patch)
- [patchForEntity](HttpClient.md#patchforentity)
- [post](HttpClient.md#post)
- [postForEntity](HttpClient.md#postforentity)
- [put](HttpClient.md#put)
- [putForEntity](HttpClient.md#putforentity)
- [request](HttpClient.md#request)

## Methods

### delete

▸ **delete**(`url`, `options?`): `Promise`<`any`\>

Send a request with the DELETE method to the specified URL using the options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:366](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L366)

___

### get

▸ **get**(`url`, `options?`): `Promise`<`any`\>

Send a request with the GET method to the specified URL using the options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:360](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L360)

___

### patch

▸ **patch**(`url`, `options?`): `Promise`<`any`\>

Send a request with the PATCH method to the specified URL using the options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:384](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L384)

___

### patchForEntity

▸ **patchForEntity**<`T`\>(`url`, `body`, `options?`): `Promise`<`any`\>

Send a request with the PATCH method to the specified URL using the options and automatically set the body

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `body` | `T` | the object to be used as body |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:405](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L405)

___

### post

▸ **post**(`url`, `options?`): `Promise`<`any`\>

Send a request with the POST method to the specified URL using the options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:372](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L372)

___

### postForEntity

▸ **postForEntity**<`T`\>(`url`, `body`, `options?`): `Promise`<`any`\>

Send a request with the POST method to the specified URL using the options and automatically set the body

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `body` | `T` | the object to be used as body |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:391](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L391)

___

### put

▸ **put**(`url`, `options?`): `Promise`<`any`\>

Send a request with the PUT method to the specified URL using the options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:378](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L378)

___

### putForEntity

▸ **putForEntity**<`T`\>(`url`, `body`, `options?`): `Promise`<`any`\>

Send a request with the PUT method to the specified URL using the options and automatically set the body

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `body` | `T` | the object to be used as body |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:398](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L398)

___

### request

▸ **request**(`url`, `options?`): `Promise`<`any`\>

Send a request to the URL using the method in the options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | the URL |
| `options?` | `any` | the options used. The options can override default values for charset or type for the current request. |

#### Returns

`Promise`<`any`\>

#### Defined in

[index.ts:411](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L411)
