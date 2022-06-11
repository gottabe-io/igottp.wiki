[igottp](../../igottp#readme) / [Exports](modules) / HttpClientBuilder

# Interface: HttpClientBuilder

## Table of contents

### Methods

- [build](#build)
- [withBaseUrl](#withbaseurl)
- [withCharset](#withcharset)
- [withFetchInvoker](#withfetchinvoker)
- [withHeaderSetCallback](#withheadersetcallback)
- [withPredefinedHeaders](#withpredefinedheaders)
- [withResponseHeadersCallback](#withresponseheaderscallback)
- [withType](#withtype)

## Methods

### build

▸ **build**(): [`HttpClient`](HttpClient)

Build the HTTP client

#### Returns

[`HttpClient`](HttpClient)

#### Defined in

[index.ts:567](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L567)

___

### withBaseUrl

▸ **withBaseUrl**(`baseUrl`): `DefaultHttpClientBuilder`

The HTTP client will use a base URL for requests

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `baseUrl` | `string` | the base URL |

#### Returns

`DefaultHttpClientBuilder`

#### Defined in

[index.ts:520](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L520)

___

### withCharset

▸ **withCharset**(`charset`): [`HttpClientBuilder`]()

Sets a Charset to be used

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `charset` | `string` | the charset |

#### Returns

[`HttpClientBuilder`]()

#### Defined in

[index.ts:556](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L556)

___

### withFetchInvoker

▸ **withFetchInvoker**(`fetchInvoker`): [`HttpClientBuilder`]()

Set a function to call fetch

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fetchInvoker` | `FetchInvoker` | the fetch invoker |

#### Returns

[`HttpClientBuilder`]()

#### Defined in

[index.ts:562](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L562)

___

### withHeaderSetCallback

▸ **withHeaderSetCallback**(`headerSetCallback`): [`HttpClientBuilder`]()

A callback to change request headers

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `headerSetCallback` | `HeaderSetCallback` | the callback function |

#### Returns

[`HttpClientBuilder`]()

#### Defined in

[index.ts:532](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L532)

___

### withPredefinedHeaders

▸ **withPredefinedHeaders**(`predefHeaders`): [`HttpClientBuilder`]()

The HTTP client will send these headers on every request it sends

#### Parameters

| Name | Type |
| :------ | :------ |
| `predefHeaders` | `any` |

#### Returns

[`HttpClientBuilder`]()

#### Defined in

[index.ts:526](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L526)

___

### withResponseHeadersCallback

▸ **withResponseHeadersCallback**(`responseHeadersCallback`): [`HttpClientBuilder`]()

A callback to retrieve the response headers

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `responseHeadersCallback` | `HeaderGetCallback` | the callback function |

#### Returns

[`HttpClientBuilder`]()

#### Defined in

[index.ts:538](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L538)

___

### withType

▸ **withType**(`type`): [`HttpClientBuilder`]()

Specifies the type of the request for all requests.
<p>Possible types are:</p>
<ul>
<li>'json' - when this type is set the client will serialize and deserialize the bodies of the request and response to JSON</li>
<li>'blob' - with this value the client will send the data as FormData and the response will be converted to Blob</li>
<li>'form' - this type will clients send data as FormData and it will return the default response from fetch</li>
</ul>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | `string` | the type of the requests |

#### Returns

[`HttpClientBuilder`]()

#### Defined in

[index.ts:550](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L550)
