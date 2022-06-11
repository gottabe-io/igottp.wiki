Welcome to the igottp wiki!

# Quick start

The quick start can be found on the [README](../../igottp#readme) page

# API-Docs

The API-Docs can be found here on the wiki.

## Table of contents

### Interfaces

- [HttpClient](HttpClient)
- [HttpClientBuilder](HttpClientBuilder)

### Variables

- [HttpHeaders](#httpheaders)

### Functions

- [builder](#builder)

## Variables

### HttpHeaders

• `Const` **HttpHeaders**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `ACCEPT` | `string` | The HTTP Accept header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.3.2">Section 5.3.2 of RFC 7231</a> |
| `ACCEPT_CHARSET` | `string` | The HTTP Accept-Charset header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.3.3">Section 5.3.3 of RFC 7231</a> |
| `ACCEPT_ENCODING` | `string` | The HTTP Accept-Encoding header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.3.4">Section 5.3.4 of RFC 7231</a> |
| `ACCEPT_LANGUAGE` | `string` | The HTTP Accept-Language header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.3.5">Section 5.3.5 of RFC 7231</a> |
| `ACCEPT_RANGES` | `string` | The HTTP Accept-Ranges header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7233#section-2.3">Section 5.3.5 of RFC 7233</a> |
| `ACCESS_CONTROL_ALLOW_CREDENTIALS` | `string` | The CORS Access-Control-Allow-Credentials response header field name.  **`see`** <a href="https://www.w3.org/TR/cors/">CORS W3C recommendation</a> |
| `ACCESS_CONTROL_ALLOW_HEADERS` | `string` | The CORS Access-Control-Allow-Headers response header field name.  **`see`** <a href="https://www.w3.org/TR/cors/">CORS W3C recommendation</a> |
| `ACCESS_CONTROL_ALLOW_METHODS` | `string` | The CORS Access-Control-Allow-Methods response header field name.  **`see`** <a href="https://www.w3.org/TR/cors/">CORS W3C recommendation</a> |
| `ACCESS_CONTROL_ALLOW_ORIGIN` | `string` | The CORS Access-Control-Allow-Origin response header field name.  **`see`** <a href="https://www.w3.org/TR/cors/">CORS W3C recommendation</a> |
| `ACCESS_CONTROL_EXPOSE_HEADERS` | `string` | The CORS Access-Control-Expose-Headers response header field name.  **`see`** <a href="https://www.w3.org/TR/cors/">CORS W3C recommendation</a> |
| `ACCESS_CONTROL_MAX_AGE` | `string` | The CORS Access-Control-Max-Age response header field name.  **`see`** <a href="https://www.w3.org/TR/cors/">CORS W3C recommendation</a> |
| `ACCESS_CONTROL_REQUEST_HEADERS` | `string` | The CORS Access-Control-Request-Headers request header field name.  **`see`** <a href="https://www.w3.org/TR/cors/">CORS W3C recommendation</a> |
| `ACCESS_CONTROL_REQUEST_METHOD` | `string` | The CORS Access-Control-Request-Method request header field name.  **`see`** <a href="https://www.w3.org/TR/cors/">CORS W3C recommendation</a> |
| `AGE` | `string` | The HTTP Age header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7234#section-5.1">Section 5.1 of RFC 7234</a> |
| `ALLOW` | `string` | The HTTP Allow header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-7.4.1">Section 7.4.1 of RFC 7231</a> |
| `AUTHORIZATION` | `string` | The HTTP Authorization header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7235#section-4.2">Section 4.2 of RFC 7235</a> |
| `CACHE_CONTROL` | `string` | The HTTP Cache-Control header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7234#section-5.2">Section 5.2 of RFC 7234</a> |
| `CONNECTION` | `string` | The HTTP Connection header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7230#section-6.1">Section 6.1 of RFC 7230</a> |
| `CONTENT_DISPOSITION` | `string` | The HTTP Content-Disposition header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc6266">RFC 6266</a> |
| `CONTENT_ENCODING` | `string` | The HTTP Content-Encoding header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-3.1.2.2">Section 3.1.2.2 of RFC 7231</a> |
| `CONTENT_LANGUAGE` | `string` | The HTTP Content-Language header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-3.1.3.2">Section 3.1.3.2 of RFC 7231</a> |
| `CONTENT_LENGTH` | `string` | The HTTP Content-Length header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7230#section-3.3.2">Section 3.3.2 of RFC 7230</a> |
| `CONTENT_LOCATION` | `string` | The HTTP Content-Location header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-3.1.4.2">Section 3.1.4.2 of RFC 7231</a> |
| `CONTENT_RANGE` | `string` | The HTTP Content-Range header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7233#section-4.2">Section 4.2 of RFC 7233</a> |
| `CONTENT_TYPE` | `string` | The HTTP Content-Type header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-3.1.1.5">Section 3.1.1.5 of RFC 7231</a> |
| `COOKIE` | `string` | The HTTP Cookie header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc2109#section-4.3.4">Section 4.3.4 of RFC 2109</a> |
| `DATE` | `string` | The HTTP Date header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-7.1.1.2">Section 7.1.1.2 of RFC 7231</a> |
| `ETAG` | `string` | The HTTP ETag header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7232#section-2.3">Section 2.3 of RFC 7232</a> |
| `EXPECT` | `string` | The HTTP Expect header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.1.1">Section 5.1.1 of RFC 7231</a> |
| `EXPIRES` | `string` | The HTTP Expires header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7234#section-5.3">Section 5.3 of RFC 7234</a> |
| `FROM` | `string` | The HTTP From header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.5.1">Section 5.5.1 of RFC 7231</a> |
| `HOST` | `string` | The HTTP Host header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7230#section-5.4">Section 5.4 of RFC 7230</a> |
| `IF_MATCH` | `string` | The HTTP If-Match header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7232#section-3.1">Section 3.1 of RFC 7232</a> |
| `IF_MODIFIED_SINCE` | `string` | The HTTP If-Modified-Since header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7232#section-3.3">Section 3.3 of RFC 7232</a> |
| `IF_NONE_MATCH` | `string` | The HTTP If-None-Match header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7232#section-3.2">Section 3.2 of RFC 7232</a> |
| `IF_RANGE` | `string` | The HTTP If-Range header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7233#section-3.2">Section 3.2 of RFC 7233</a> |
| `IF_UNMODIFIED_SINCE` | `string` | The HTTP If-Unmodified-Since header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7232#section-3.4">Section 3.4 of RFC 7232</a> |
| `LAST_MODIFIED` | `string` | The HTTP Last-Modified header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7232#section-2.2">Section 2.2 of RFC 7232</a> |
| `LINK` | `string` | The HTTP Link header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc5988">RFC 5988</a> |
| `LOCATION` | `string` | The HTTP Location header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-7.1.2">Section 7.1.2 of RFC 7231</a> |
| `MAX_FORWARDS` | `string` | The HTTP Max-Forwards header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.1.2">Section 5.1.2 of RFC 7231</a> |
| `ORIGIN` | `string` | The HTTP Origin header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc6454">RFC 6454</a> |
| `PRAGMA` | `string` | The HTTP Pragma header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7234#section-5.4">Section 5.4 of RFC 7234</a> |
| `PROXY_AUTHENTICATE` | `string` | The HTTP Proxy-Authenticate header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7235#section-4.3">Section 4.3 of RFC 7235</a> |
| `PROXY_AUTHORIZATION` | `string` | The HTTP Proxy-Authorization header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7235#section-4.4">Section 4.4 of RFC 7235</a> |
| `RANGE` | `string` | The HTTP Range header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7233#section-3.1">Section 3.1 of RFC 7233</a> |
| `REFERER` | `string` | The HTTP Referer header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.5.2">Section 5.5.2 of RFC 7231</a> |
| `RETRY_AFTER` | `string` | The HTTP Retry-After header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-7.1.3">Section 7.1.3 of RFC 7231</a> |
| `SERVER` | `string` | The HTTP Server header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-7.4.2">Section 7.4.2 of RFC 7231</a> |
| `SET_COOKIE` | `string` | The HTTP Set-Cookie header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc2109#section-4.2.2">Section 4.2.2 of RFC 2109</a> |
| `SET_COOKIE2` | `string` | The HTTP Set-Cookie2 header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc2965">RFC 2965</a> |
| `TE` | `string` | The HTTP TE header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7230#section-4.3">Section 4.3 of RFC 7230</a> |
| `TRAILER` | `string` | The HTTP Trailer header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7230#section-4.4">Section 4.4 of RFC 7230</a> |
| `TRANSFER_ENCODING` | `string` | The HTTP Transfer-Encoding header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7230#section-3.3.1">Section 3.3.1 of RFC 7230</a> |
| `UPGRADE` | `string` | The HTTP Upgrade header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7230#section-6.7">Section 6.7 of RFC 7230</a> |
| `USER_AGENT` | `string` | The HTTP User-Agent header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-5.5.3">Section 5.5.3 of RFC 7231</a> |
| `VARY` | `string` | The HTTP Vary header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7231#section-7.1.4">Section 7.1.4 of RFC 7231</a> |
| `VIA` | `string` | The HTTP Via header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7230#section-5.7.1">Section 5.7.1 of RFC 7230</a> |
| `WARNING` | `string` | The HTTP Warning header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7234#section-5.5">Section 5.5 of RFC 7234</a> |
| `WWW_AUTHENTICATE` | `string` | The HTTP WWW-Authenticate header field name.  **`see`** <a href="https://tools.ietf.org/html/rfc7235#section-4.1">Section 4.1 of RFC 7235</a> |

#### Defined in

[index.ts:18](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L18)

## Functions

### builder

▸ **builder**(): [`HttpClientBuilder`](HttpClientBuilder)

Create a builder

#### Returns

[`HttpClientBuilder`](HttpClientBuilder)

#### Defined in

[index.ts:660](https://github.com/gottabe-io/igottp/blob/694ca23/src/index.ts#L660)
