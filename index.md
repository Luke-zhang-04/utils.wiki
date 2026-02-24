# Module: index

## Table of contents

### References

- [Statuses](../wiki/index#statuses)
- [entries](../wiki/index#entries)
- [ifilter](../wiki/index#ifilter)
- [imap](../wiki/index#imap)
- [ireduce](../wiki/index#ireduce)
- [phraseStatuses](../wiki/index#phrasestatuses)
- [statuses](../wiki/index#statuses-1)

### Namespaces

- [default](../wiki/index.default)

### Enumerations

- [Status](../wiki/index.Status)

### Type Aliases

- [IsAllPartial](../wiki/index#isallpartial)
- [IsAllPartialNullable](../wiki/index#isallpartialnullable)
- [IterableValue](../wiki/index#iterablevalue)
- [MaybePromise](../wiki/index#maybepromise)
- [PartialNullable](../wiki/index#partialnullable)
- [Tuple](../wiki/index#tuple)

### Variables

- [phraseStatus](../wiki/index#phrasestatus)
- [status](../wiki/index#status)

### Functions

- [accumulate](../wiki/index#accumulate)
- [arrayToChunks](../wiki/index#arraytochunks)
- [baseGcd](../wiki/index#basegcd)
- [between](../wiki/index#between)
- [capitalizeFirst](../wiki/index#capitalizefirst)
- [ceil](../wiki/index#ceil)
- [chain](../wiki/index#chain)
- [choice](../wiki/index#choice)
- [compress](../wiki/index#compress)
- [count](../wiki/index#count)
- [createWrappedText](../wiki/index#createwrappedtext)
- [cycle](../wiki/index#cycle)
- [debounce](../wiki/index#debounce)
- [dropWhile](../wiki/index#dropwhile)
- [enumerate](../wiki/index#enumerate)
- [escapeRegex](../wiki/index#escaperegex)
- [filter](../wiki/index#filter)
- [filterMap](../wiki/index#filtermap)
- [floor](../wiki/index#floor)
- [gcd](../wiki/index#gcd)
- [getPrimesUpTo](../wiki/index#getprimesupto)
- [increment](../wiki/index#increment)
- [inlineTry](../wiki/index#inlinetry)
- [inlineTryPromise](../wiki/index#inlinetrypromise)
- [isEqual](../wiki/index#isequal)
- [isEqualArray](../wiki/index#isequalarray)
- [isEqualObject](../wiki/index#isequalobject)
- [isErrorLike](../wiki/index#iserrorlike)
- [isObject](../wiki/index#isobject)
- [isPrime](../wiki/index#isprime)
- [islice](../wiki/index#islice)
- [map](../wiki/index#map)
- [objectEntries](../wiki/index#objectentries)
- [omit](../wiki/index#omit)
- [pick](../wiki/index#pick)
- [pickAll](../wiki/index#pickall)
- [randint](../wiki/index#randint)
- [range](../wiki/index#range)
- [reduce](../wiki/index#reduce)
- [repeat](../wiki/index#repeat)
- [round](../wiki/index#round)
- [runIfDefined](../wiki/index#runifdefined)
- [shuffle](../wiki/index#shuffle)
- [takeWhile](../wiki/index#takewhile)
- [toTitleCase](../wiki/index#totitlecase)
- [trunc](../wiki/index#trunc)
- [uniform](../wiki/index#uniform)
- [zip](../wiki/index#zip)

## References

### Statuses

Renames and re-exports [Status](../wiki/index.Status)

___

### entries

Renames and re-exports [objectEntries](../wiki/index#objectentries)

___

### ifilter

Renames and re-exports [filter](../wiki/index#filter)

___

### imap

Renames and re-exports [map](../wiki/index#map)

___

### ireduce

Renames and re-exports [reduce](../wiki/index#reduce)

___

### phraseStatuses

Renames and re-exports [phraseStatus](../wiki/index#phrasestatus)

___

### statuses

Renames and re-exports [status](../wiki/index#status)

## Type Aliases

### IsAllPartial

Ƭ **IsAllPartial**\<`T`\>: `Partial`\<`T`\> extends `T` ? ``true`` : ``false``

Evaluates to `true` if all properties in `T` are optional, `false` otherwise

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[types.ts:49](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/types.ts#L49)

___

### IsAllPartialNullable

Ƭ **IsAllPartialNullable**\<`T`\>: [`PartialNullable`](../wiki/index#partialnullable)\<`T`\> extends `T` ? ``true`` : ``false``

Evaluates to `true` if all properties in `T` are optional AND nullable, `false` otherwise

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[types.ts:52](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/types.ts#L52)

___

### IterableValue

Ƭ **IterableValue**\<`T`\>: `Exclude`\<`ReturnType`\<`ReturnType`\<`T`[typeof `Symbol.iterator`]\>[``"next"``]\>, `IteratorReturnResult`\<`any`\>\>[``"value"``]

Extracts the value of an iterable

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Iterable`\<`any`\> | Iterable to extract value frome |

#### Defined in

[types.ts:28](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/types.ts#L28)

___

### MaybePromise

Ƭ **MaybePromise**\<`T`\>: `Promise`\<`T`\> \| `T`

Takes type param `T` and creates a type that's either `Promise<T>` or `T`

**`Example`**

```ts
const myVar: MaybePromise<number> = 3
const myVar: MaybePromise<number> = Promise.resolve(3)
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[types.ts:43](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/types.ts#L43)

___

### PartialNullable

Ƭ **PartialNullable**\<`T`\>: \{ [P in keyof T]?: T[P] \| null }

Make all properties in `T` optional and nullable

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[types.ts:46](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/types.ts#L46)

___

### Tuple

Ƭ **Tuple**\<`T`, `L`\>: `L` extends `L` ? `number` extends `L` ? `T`[] : `TupleOf`\<`T`, `L`, []\> : `never`

Tuple of type `T` with `L` values in it

**`Example`**

```ts
type MyTuple = Tuple<string, 3> // [string, string, string]
```

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | Type that the tuple will contain |
| `L` | extends `number` | Length of tuple |

#### Defined in

[types.ts:13](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/types.ts#L13)

## Variables

### phraseStatus

• `Const` **phraseStatus**: `Object`

## Hypertext Transfer Protocol (HTTP) response status codes

HTTP response status codes indicate whether a specific HTTP request has been successfully
completed. Responses are grouped in five classes:

1. Informational responses (100–199)
2. Successful responses (200–299)
3. Redirects (300–399)
4. Client errors (400–499)
5. Server errors (500–599)

Doc comments: copyright [MDN
Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor)
under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/)

Documentation from the [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

**`See`**

[https://developer.mozilla.org/en-US/docs/Web/HTTP/Status](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `100` | ``"Continue"`` | ## 100 Continue The HTTP **`100 Continue`** informational status response code indicates that everything so far is OK and that the client should continue with the request or ignore it if it is already finished. To have a server check the request's headers, a client must send [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect)`: 100-continue` as a header in its initial request and receive a `100 Continue` status code in response before sending the body. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100) |
| `101` | ``"Switching Protocols"`` | ## 101 Switching Protocols The HTTP **`101 Switching Protocols`** response code indicates a protocol to which the server switches. The protocol is specified in the [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) request header received from a client. The server includes in this response an [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) response header to indicate the protocol it switched to. The process is described in the following article: [Protocol upgrade mechanism](/en-US/docs/Web/HTTP/Protocol_upgrade_mechanism). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101) |
| `102` | ``"Processing"`` | ## Processing **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** A WebDAV request may contain many sub-requests involving file operations, requiring a long time to complete the request. This code indicates that the server has received and is processing the request, but no response is available yet. This prevents the client from timing out and assuming the request was lost. |
| `103` | ``"Early Hints"`` | ## 103 Early Hints The HTTP **`103 Early Hints`** [information response](/en-US/docs/Web/HTTP/Status#information_responses) may be sent by a server while it is still preparing a response, with hints about the sites and resources that the server is expecting the final response will link. This allows a browser to [preconnect](/en-US/docs/Web/HTML/Attributes/rel/preconnect) to sites or start [preloading](/en-US/docs/Web/HTML/Attributes/rel/preload) resources even before the server has prepared and sent that final response. The early hint response is primarily intended for use with the [`Link`](/en-US/docs/Web/HTTP/Headers/Link) header, which indicates the resources to be loaded. It may also contain a [`Content-Security-Policy`](/en-US/docs/Web/HTTP/CSP) header that is enforced while processing the early hint. A server might send multiple `103` responses, for example, following a redirect. Browsers only process the first early hint response, and this response must be discarded if the request results in a cross-origin redirect. Preloaded resources from the early hint are effectively pre-pended to the `Document`'s head element, and then followed by the resources loaded in the final response. **Note:** For compatibility reasons [it is recommended](https://www.rfc-editor.org/rfc/rfc8297#section-3) to only send HTTP `103 Early Hints` responses over HTTP/2 or later, unless the client is known to handle informational responses correctly. Most browsers limit support to HTTP/2 or later for this reason. See [browser compatibility](#browser_compatibility) below. Despite this, the examples below use HTTP/1.1-style notation as per usual convention. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103) |
| `200` | ``"Ok"`` | ## 200 OK The HTTP **`200 OK`** success status response code indicates that the request has succeeded. A 200 response is cacheable by default. The meaning of a success depends on the HTTP request method: The successful result of a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) or a [`DELETE`](/en-US/docs/Web/HTTP/Methods/DELETE) is often not a `200 OK` but a [`204`](/en-US/docs/Web/HTTP/Status/204) `No Content` (or a [`201`](/en-US/docs/Web/HTTP/Status/201) `Created` when the resource is uploaded for the first time). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200) |
| `201` | ``"Created"`` | ## 201 Created The HTTP **`201 Created`** success status response code indicates that the request has succeeded and has led to the creation of a resource. The new resource, or a description and link to the new resource, is effectively created before the response is sent back and the newly created items are returned in the body of the message, located at either the URL of the request, or at the URL in the value of the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. The common use case of this status code is as the result of a [`POST`](/en-US/docs/Web/HTTP/Methods/POST) request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201) |
| `202` | ``"Accepted"`` | ## 202 Accepted The HyperText Transfer Protocol (HTTP) **`202 Accepted`** response status code indicates that the request has been accepted for processing, but the processing has not been completed; in fact, processing may not have started yet. The request might or might not eventually be acted upon, as it might be disallowed when processing actually takes place. 202 is non-committal, meaning that there is no way for the HTTP to later send an asynchronous response indicating the outcome of processing the request. It is intended for cases where another process or server handles the request, or for batch processing. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202) |
| `203` | ``"Non-Authoritative Information"`` | ## 203 Non-Authoritative Information The HTTP **`203 Non-Authoritative Information`** response status indicates that the request was successful but the enclosed payload has been modified by a transforming [proxy](/en-US/docs/Glossary/Proxy_server) from that of the origin server's [`200`](/en-US/docs/Web/HTTP/Status/200) (`OK`) response. The `203` response is similar to the value [`214`](/en-US/docs/Web/HTTP/Headers/Warning#warning_codes), meaning `Transformation Applied`, of the [`Warning`](/en-US/docs/Web/HTTP/Headers/Warning) header code, which has the additional advantage of being applicable to responses with any status code. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/203](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/203) |
| `204` | ``"No Content"`` | ## 204 No Content The HTTP **`204 No Content`** success status response code indicates that a request has succeeded, but that the client doesn't need to navigate away from its current page. This might be used, for example, when implementing "save and continue editing" functionality for a wiki site. In this case a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) request would be used to save the page, and the `204 No Content` response would be sent to indicate that the editor should not be replaced by some other page. A 204 response is cacheable by default (an [`ETag`](/en-US/docs/Web/HTTP/Headers/ETag) header is included in such a response). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204) |
| `205` | ``"Reset Content"`` | ## 205 Reset Content The HTTP **`205 Reset Content`** response status tells the client to reset the document view, so for example to clear the content of a form, reset a canvas state, or to refresh the UI. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205) |
| `206` | ``"Partial Content"`` | ## 206 Partial Content The HTTP **`206 Partial Content`** success status response code indicates that the request has succeeded and the body contains the requested ranges of data, as described in the [`Range`](/en-US/docs/Web/HTTP/Headers/Range) header of the request. If there is only one range, the [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) of the whole response is set to the type of the document, and a [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) is provided. If several ranges are sent back, the [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) is set to `multipart/byteranges` and each fragment covers one range, with [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) and [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) describing it. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206) |
| `207` | ``"Multi Status"`` | ## Multi-Status **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The message body that follows is an XML message and can contain a number of separate response codes, depending on how many sub-requests were made. |
| `208` | ``"Already Reported"`` | ## Already Reported **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The members of a DAV binding have already been enumerated in a preceding part of the (multistatus) response, and are not being included again. |
| `226` | ``"IM Used"`` | ## IM Used **[HTTP Delta encoding](https://datatracker.ietf.org/doc/html/rfc3229)** The server has fulfilled a `GET` request for the resource, and the response is a representation of the result of one or more instance-manipulations applied to the current instance. |
| `300` | ``"Multiple Choices"`` | ## 300 Multiple Choices The HTTP **`300 Multiple Choices`** redirect status response code indicates that the request has more than one possible response. The user-agent or the user should choose one of them. As there is no standardized way of choosing one of the responses, this response code is very rarely used. If the server has a preferred choice, it should generate a [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/300](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/300) |
| `301` | ``"Moved Permanently"`` | ## 301 Moved Permanently The HyperText Transfer Protocol (HTTP) **`301 Moved Permanently`** redirect status response code indicates that the requested resource has been definitively moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. A browser redirects to the new URL and search engines update their links to the resource. **Note:** Although the [specification](#specifications) requires the method and the body to remain unchanged when the redirection is performed, not all user-agents meet this requirement. Use the `301` code only as a response for [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) methods and use the [`308 Permanent Redirect`](/en-US/docs/Web/HTTP/Status/308) for [`POST`](/en-US/docs/Web/HTTP/Methods/POST) methods instead, as the method change is explicitly prohibited with this status. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301) |
| `302` | ``"Found"`` | ## 302 Found The HyperText Transfer Protocol (HTTP) **`302 Found`** redirect status response code indicates that the resource requested has been temporarily moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. A browser redirects to this page but search engines don't update their links to the resource (in 'SEO-speak', it is said that the 'link-juice' is not sent to the new URL). Even if the specification requires the method (and the body) not to be altered when the redirection is performed, not all user-agents conform here - you can still find this type of bugged software out there. It is therefore recommended to set the `302` code only as a response for [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) methods and to use [`307 Temporary Redirect`](/en-US/docs/Web/HTTP/Status/307) instead, as the method change is explicitly prohibited in that case. In the cases where you want the method used to be changed to [`GET`](/en-US/docs/Web/HTTP/Methods/GET), use [`303 See Other`](/en-US/docs/Web/HTTP/Status/303) instead. This is useful when you want to give a response to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) method that is not the uploaded resource but a confirmation message such as: 'you successfully uploaded XYZ'. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302) |
| `303` | ``"See Other"`` | ## 303 See Other The HyperText Transfer Protocol (HTTP) **`303 See Other`** redirect status response code indicates that the redirects don't link to the requested resource itself, but to another page (such as a confirmation page, a representation of a real-world object — see [HTTP range-14](https://en.wikipedia.org/wiki/HTTPRange-14) — or an upload-progress page). This response code is often sent back as a result of [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) or [`POST`](/en-US/docs/Web/HTTP/Methods/POST). The method used to display this redirected page is always [`GET`](/en-US/docs/Web/HTTP/Methods/GET). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303) |
| `304` | ``"Not Modified"`` | ## 304 Not Modified The HTTP **`304 Not Modified`** client redirection response code indicates that there is no need to retransmit the requested resources. This response code is sent when the request is a conditional [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) request with an [`If-None-Match`](/en-US/docs/Web/HTTP/Headers/If-None-Match) or an [`If-Modified-Since`](/en-US/docs/Web/HTTP/Headers/If-Modified-Since) header and the condition evaluates to false. It is an implicit redirection to a cached resource that would have resulted in a [`200`](/en-US/docs/Web/HTTP/Status/200) `OK` response if the condition evaluated to true. The response must not contain a body and must include the headers that would have been sent in an equivalent [`200`](/en-US/docs/Web/HTTP/Status/200) `OK` response: [`Cache-Control`](/en-US/docs/Web/HTTP/Headers/Cache-Control), [`Content-Location`](/en-US/docs/Web/HTTP/Headers/Content-Location), [`Date`](/en-US/docs/Web/HTTP/Headers/Date), [`ETag`](/en-US/docs/Web/HTTP/Headers/ETag), [`Expires`](/en-US/docs/Web/HTTP/Headers/Expires), and [`Vary`](/en-US/docs/Web/HTTP/Headers/Vary). **Note:** Many [developer tools' network panels](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html) of browsers create extraneous requests leading to `304` responses, so that access to the local cache is visible to developers. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304) |
| `305` | ``"Use Proxy"`` | ## Use Proxy The requested resource is available only through a proxy, the address for which is provided in the response. Many HTTP clients (such as Mozilla and Internet Explorer) do not correctly handle responses with this status code, primarily for security reasons. **`Deprecated`** Due to security concerns regarding in-band configuration of a proxy **`Since`** HTTP/1.1 |
| `306` | ``"Switch Proxy"`` | ## Switch Proxy Originally meant "Subsequent requests should use the specified proxy". **`Deprecated`** No longer used **`Since`** HTTP/1.1 |
| `307` | ``"Temporary Redirect"`` | ## 307 Temporary Redirect [HTTP](/en-US/docs/Glossary/HTTP) **`307 Temporary Redirect`** redirect status response code indicates that the resource requested has been temporarily moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. The method and the body of the original request are reused to perform the redirected request. In the cases where you want the method used to be changed to [`GET`](/en-US/docs/Web/HTTP/Methods/GET), use [`303 See Other`](/en-US/docs/Web/HTTP/Status/303) instead. This is useful when you want to give an answer to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) method that is not the uploaded resources, but a confirmation message (like "You successfully uploaded XYZ"). The only difference between `307` and [`302`](/en-US/docs/Web/HTTP/Status/302) is that `307` guarantees that the method and the body will not be changed when the redirected request is made. With `302`, some old clients were incorrectly changing the method to [`GET`](/en-US/docs/Web/HTTP/Methods/GET): the behavior with non-`GET` methods and `302` is then unpredictable on the Web, whereas the behavior with `307` is predictable. For `GET` requests, their behavior is identical. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307) |
| `308` | ``"Permanent Redirect"`` | ## 308 Permanent Redirect The HyperText Transfer Protocol (HTTP) **`308 Permanent Redirect`** redirect status response code indicates that the resource requested has been definitively moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. A browser redirects to this page and search engines update their links to the resource (in 'SEO-speak', it is said that the 'link-juice' is sent to the new URL). The request method and the body will not be altered, whereas [`301`](/en-US/docs/Web/HTTP/Status/301) may incorrectly sometimes be changed to a [`GET`](/en-US/docs/Web/HTTP/Methods/GET) method. **Note:** Some Web applications may use the `308 Permanent Redirect` in a non-standard way and for other purposes. For example, Google Drive uses a `308 Resume Incomplete` response to indicate to the client when an incomplete upload stalled. (See [Perform a resumable download](https://developers.google.com/drive/api/guides/manage-uploads) on Google Drive documentation.) Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308) |
| `400` | ``"Bad Request"`` | ## 400 Bad Request The HyperText Transfer Protocol (HTTP) **`400 Bad Request`** response status code indicates that the server cannot or will not process the request due to something that is perceived to be a client error (for example, malformed request syntax, invalid request message framing, or deceptive request routing). **Warning:** The client should not repeat this request without modification. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400) |
| `401` | ``"Unauthorized"`` | ## 401 Unauthorized The HyperText Transfer Protocol (HTTP) **`401 Unauthorized`** response status code indicates that the client request has not been completed because it lacks valid authentication credentials for the requested resource. This status code is sent with an HTTP [`WWW-Authenticate`](/en-US/docs/Web/HTTP/Headers/WWW-Authenticate) response header that contains information on how the client can request for the resource again after prompting the user for authentication credentials. This status code is similar to the [`403 Forbidden`](/en-US/docs/Web/HTTP/Status/403) status code, except that in situations resulting in this status code, user authentication can allow access to the resource. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401) |
| `402` | ``"Payment Required"`` | ## 402 Payment Required **Experimental:** **This is an [experimental technology](/en-US/docs/MDN/Writing_guidelines/Experimental_deprecated_obsolete#experimental)** Check the [Browser compatibility table](#browser_compatibility) carefully before using this in production. The HTTP **`402 Payment Required`** is a nonstandard response status code that is reserved for future use. This status code was created to enable digital cash or (micro) payment systems and would indicate that the requested content is not available until the client makes a payment. Sometimes, this status code indicates that the request cannot be processed until the client makes a payment. However, no standard use convention exists and different entities use it in different contexts. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402) |
| `403` | ``"Forbidden"`` | ## 403 Forbidden The HTTP **`403 Forbidden`** response status code indicates that the server understands the request but refuses to authorize it. This status is similar to [`401`](/en-US/docs/Web/HTTP/Status/401), but for the **`403 Forbidden`** status code, re-authenticating makes no difference. The access is tied to the application logic, such as insufficient rights to a resource. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403) |
| `404` | ``"Not Found"`` | ## 404 Not Found The HTTP **`404 Not Found`** response status code indicates that the server cannot find the requested resource. Links that lead to a 404 page are often called broken or dead links and can be subject to [link rot](https://en.wikipedia.org/wiki/Link_rot). A 404 status code only indicates that the resource is missing: not whether the absence is temporary or permanent. If a resource is permanently removed, use the [`410`](/en-US/docs/Web/HTTP/Status/410) (Gone) status instead. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) |
| `405` | ``"Method Not Allowed"`` | ## 405 Method Not Allowed The HyperText Transfer Protocol (HTTP) **`405 Method Not Allowed`** response status code indicates that the server knows the request method, but the target resource doesn't support this method. The server **must** generate an **`Allow`** header field in a 405 status code response. The field must contain a list of methods that the target resource currently supports. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405) |
| `406` | ``"Not Acceptable"`` | ## 406 Not Acceptable The HyperText Transfer Protocol (HTTP) **`406 Not Acceptable`** client error response code indicates that the server cannot produce a response matching the list of acceptable values defined in the request's proactive [content negotiation](/en-US/docs/Web/HTTP/Content_negotiation) headers, and that the server is unwilling to supply a default representation. Proactive content negotiation headers include: In practice, this error is very rarely used. Instead of responding using this error code, which would be cryptic for the end user and difficult to fix, servers ignore the relevant header and serve an actual page to the user. It is assumed that even if the user won't be completely happy, they will prefer this to an error code. If a server returns such an error status, the body of the message should contain the list of the available representations of the resources, allowing the user to choose among them. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/406](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/406) |
| `407` | ``"Proxy Authentication Required"`` | ## 407 Proxy Authentication Required The HTTP **`407 Proxy Authentication Required`** client error status response code indicates that the request has not been applied because it lacks valid authentication credentials for a [proxy server](/en-US/docs/Glossary/Proxy_server) that is between the browser and the server that can access the requested resource. This status is sent with a [`Proxy-Authenticate`](/en-US/docs/Web/HTTP/Headers/Proxy-Authenticate) header that contains information on how to authorize correctly. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/407](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/407) |
| `408` | ``"Request Timeout"`` | ## 408 Request Timeout The HyperText Transfer Protocol (HTTP) **`408 Request Timeout`** response status code means that the server would like to shut down this unused connection. It is sent on an idle connection by some servers, _even without any previous request by the client_. A server should send the "close" [`Connection`](/en-US/docs/Web/HTTP/Headers/Connection) header field in the response, since `408` implies that the server has decided to close the connection rather than continue waiting. This response is used much more since some browsers, like Chrome, Firefox 27+, and IE9, use HTTP pre-connection mechanisms to speed up surfing. **Note:** some servers merely shut down the connection without sending this message. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408) |
| `409` | ``"Conflict"`` | ## 409 Conflict The HTTP **`409 Conflict`** response status code indicates a request conflict with the current state of the target resource. Conflicts are most likely to occur in response to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) request. For example, you may get a 409 response when uploading a file that is older than the existing one on the server, resulting in a version control conflict. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409) |
| `410` | ``"Gone"`` | ## 410 Gone The HyperText Transfer Protocol (HTTP) **`410 Gone`** client error response code indicates that access to the target resource is no longer available at the origin server and that this condition is likely to be permanent. If you don't know whether this condition is temporary or permanent, a [`404`](/en-US/docs/Web/HTTP/Status/404) status code should be used instead. **Note:** A 410 response is cacheable by default. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410) |
| `411` | ``"Length Required"`` | ## 411 Length Required The HyperText Transfer Protocol (HTTP) **`411 Length Required`** client error response code indicates that the server refuses to accept the request without a defined [`Content-Length`](/en-US/docs/Web/HTTP/Headers/Content-Length) header. **Note:** by specification, when sending data in a series of chunks, the `Content-Length` header is omitted and at the beginning of each chunk you need to add the length of the current chunk in hexadecimal format. See [`Transfer-Encoding`](/en-US/docs/Web/HTTP/Headers/Transfer-Encoding) for more details. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/411](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/411) |
| `412` | ``"Precondition Failed"`` | ## 412 Precondition Failed The HyperText Transfer Protocol (HTTP) **`412 Precondition Failed`** client error response code indicates that access to the target resource has been denied. This happens with conditional requests on methods other than [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) when the condition defined by the [`If-Unmodified-Since`](/en-US/docs/Web/HTTP/Headers/If-Unmodified-Since) or [`If-None-Match`](/en-US/docs/Web/HTTP/Headers/If-None-Match) headers is not fulfilled. In that case, the request, usually an upload or a modification of a resource, cannot be made and this error response is sent back. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412) |
| `413` | ``"Content Too Large"`` | ## 413 Content Too Large The HTTP **`413 Content Too Large`** response status code indicates that the request entity is larger than limits defined by server; the server might close the connection or return a [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header field. Prior to RFC 9110 the response phrase for the status was **`Payload Too Large`**. That name is still widely used. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/413](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/413) |
| `414` | ``"URI Too Long"`` | ## 414 URI Too Long The HTTP **`414 URI Too Long`** response status code indicates that the URI requested by the client is longer than the server is willing to interpret. There are a few rare conditions when this might occur: Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/414](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/414) |
| `415` | ``"Unsupported Media Type"`` | ## 415 Unsupported Media Type The HTTP **`415 Unsupported Media Type`** client error response code indicates that the server refuses to accept the request because the payload format is in an unsupported format. The format problem might be due to the request's indicated [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) or [`Content-Encoding`](/en-US/docs/Web/HTTP/Headers/Content-Encoding), or as a result of inspecting the data directly. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/415](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/415) |
| `416` | ``"Range Not Satisfiable"`` | ## 416 Range Not Satisfiable The HyperText Transfer Protocol (HTTP) **`416 Range Not Satisfiable`** error response code indicates that a server cannot serve the requested ranges. The most likely reason is that the document doesn't contain such ranges, or that the [`Range`](/en-US/docs/Web/HTTP/Headers/Range) header value, though syntactically correct, doesn't make sense. The `416` response message contains a [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) indicating an unsatisfied range (that is a `'*'`) followed by a `'/'` and the current length of the resource. E.g. `Content-Range: bytes *​/12777` Faced with this error, browsers usually either abort the operation (for example, a download will be considered as non-resumable) or ask for the whole document again. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/416](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/416) |
| `417` | ``"Expectation Failed"`` | ## 417 Expectation Failed The HTTP **`417 Expectation Failed`** client error response code indicates that the expectation given in the request's [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect) header could not be met. See the [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect) header for more details. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/417](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/417) |
| `418` | ``"I'm A Teapot"`` | ## 418 I'm a teapot The HTTP **`418 I'm a teapot`** client error response code indicates that the server refuses to brew coffee because it is, permanently, a teapot. A combined coffee/tea pot that is temporarily out of coffee should instead return 503. This error is a reference to Hyper Text Coffee Pot Control Protocol defined in April Fools' jokes in 1998 and 2014. Some websites use this response for requests they do not wish to handle, such as automated queries. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418) |
| `421` | ``"Misdirected Request"`` | ## Misdirected Request The request was directed at a server that is not able to produce a response. This can be sent by a server that is not configured to produce responses for the combination of scheme and authority that are included in the request URI. |
| `422` | ``"Unprocessable Content"`` | ## 422 Unprocessable Content The HyperText Transfer Protocol (HTTP) **`422 Unprocessable Content`** response status code indicates that the server understands the content type of the request entity, and the syntax of the request entity is correct, but it was unable to process the contained instructions. **Warning:** The client should not repeat this request without modification. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422) |
| `423` | ``"Locked"`` | ## Locked **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The resource that is being accessed is locked. |
| `424` | ``"Failed Dependency"`` | ## Failed Dependency **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The request failed due to failure of a previous request. |
| `426` | ``"Upgrade Required"`` | ## 426 Upgrade Required The HTTP **`426 Upgrade Required`** client error response code indicates that the server refuses to perform the request using the current protocol but might be willing to do so after the client upgrades to a different protocol. The server sends an [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) header with this response to indicate the required protocol(s). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/426](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/426) |
| `428` | ``"Precondition Required"`` | ## 428 Precondition Required The HTTP **`428 Precondition Required`** response status code indicates that the server requires the request to be [conditional](/en-US/docs/Web/HTTP/Conditional_requests). Typically, this means that a required precondition header, such as [`If-Match`](/en-US/docs/Web/HTTP/Headers/If-Match), **is missing**. When a precondition header is **not matching** the server side state, the response should be [`412`](/en-US/docs/Web/HTTP/Status/412) `Precondition Failed`. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/428](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/428) |
| `429` | ``"Too Many Requests"`` | ## 429 Too Many Requests The HTTP **`429 Too Many Requests`** response status code indicates the user has sent too many requests in a given amount of time ("rate limiting"). A [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header might be included to this response indicating how long to wait before making a new request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429) |
| `431` | ``"Request Header Fields Too Large"`` | ## 431 Request Header Fields Too Large The HTTP **`431 Request Header Fields Too Large`** response status code indicates that the server refuses to process the request because the request's [HTTP headers](/en-US/docs/Web/HTTP/Headers) are too long. The request _may_ be resubmitted after reducing the size of the request headers. 431 can be used when the **total size** of request headers is too large, or when a **single** header field is too large. To help those running into this error, indicate which of the two is the problem in the response body — ideally, also include which headers are too large. This lets users attempt to fix the problem, such as by clearing their cookies. Servers will often produce this status if: Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/431](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/431) |
| `451` | ``"Unavailable For Legal Reasons"`` | ## 451 Unavailable For Legal Reasons The HyperText Transfer Protocol (HTTP) **`451 Unavailable For Legal Reasons`** client error response code indicates that the user requested a resource that is not available due to legal reasons, such as a web page for which a legal action has been issued. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/451](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/451) |
| `500` | ``"Internal Server Error"`` | ## 500 Internal Server Error The HyperText Transfer Protocol (HTTP) **`500 Internal Server Error`** server error response code indicates that the server encountered an unexpected condition that prevented it from fulfilling the request. This error response is a generic "catch-all" response. Usually, this indicates the server cannot find a better 5xx error code to response. Sometimes, server administrators log error responses like the 500 status code with more details about the request to prevent the error from happening again in the future. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) |
| `501` | ``"Not Implemented"`` | ## 501 Not Implemented The HyperText Transfer Protocol (HTTP) **`501 Not Implemented`** server error response code means that **the server does not support the functionality required to fulfill the request**. This status can also send a [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header, telling the requester when to check back to see if the functionality is supported by then. `501` is the appropriate response when the server does not recognize the request method and is incapable of supporting it for any resource. The only methods that servers are required to support (and therefore that must not return `501`) are [`GET`](/en-US/docs/Web/HTTP/Methods/GET) and [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD). If the server _does_ recognize the method, but intentionally does not support it, the appropriate response is [`405 Method Not Allowed`](/en-US/docs/Web/HTTP/Status/405). **Note:** Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/501](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/501) |
| `502` | ``"Bad Gateway"`` | ## 502 Bad Gateway The HyperText Transfer Protocol (HTTP) **`502 Bad Gateway`** server error response code indicates that the server, while acting as a gateway or proxy, received an invalid response from the upstream server. **Note:** A [Gateway](https://en.wikipedia.org/wiki/Gateway_(telecommunications)) might refer to different things in networking and a 502 error is usually not something you can fix, but requires a fix by the web server or the proxies you are trying to get access through. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/502](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/502) |
| `503` | ``"Service Unavailable"`` | ## 503 Service Unavailable The HyperText Transfer Protocol (HTTP) **`503 Service Unavailable`** server error response code indicates that the server is not ready to handle the request. Common causes are a server that is down for maintenance or that is overloaded. This response should be used for temporary conditions and the [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) HTTP header should, if possible, contain the estimated time for the recovery of the service. **Note:** together with this response, a user-friendly page explaining the problem should be sent. Caching-related headers that are sent along with this response should be taken care of, as a 503 status is often a temporary condition and responses shouldn't usually be cached. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503) |
| `504` | ``"Gateway Timeout"`` | ## 504 Gateway Timeout The HyperText Transfer Protocol (HTTP) **`504 Gateway Timeout`** server error response code indicates that the server, while acting as a gateway or proxy, did not get a response in time from the upstream server that it needed in order to complete the request. **Note:** A [Gateway](https://en.wikipedia.org/wiki/Gateway_(telecommunications)) might refer to different things in networking and a 504 error is usually not something you can fix, but requires a fix by the web server or the proxies you are trying to get access through. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504) |
| `505` | ``"HTTP Version Not Supported"`` | ## 505 HTTP Version Not Supported The HyperText Transfer Protocol (HTTP) **`505 HTTP Version Not Supported`** response status code indicates that the HTTP version used in the request is not supported by the server. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/505](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/505) |
| `506` | ``"Variant Also Negotiates"`` | ## 506 Variant Also Negotiates The HyperText Transfer Protocol (HTTP) **`506 Variant Also Negotiates`** response status code may be given in the context of Transparent Content Negotiation (see [RFC 2295](https://datatracker.ietf.org/doc/html/rfc2295)). This protocol enables a client to retrieve the best variant of a given resource, where the server supports multiple variants. The **`Variant Also Negotiates`** status code indicates an internal server configuration error in which the chosen variant is itself configured to engage in content negotiation, so is not a proper negotiation endpoint. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/506](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/506) |
| `507` | ``"Insufficient Storage"`` | ## 507 Insufficient Storage The HyperText Transfer Protocol (HTTP) **`507 Insufficient Storage`** response status code may be given in the context of the Web Distributed Authoring and Versioning (WebDAV) protocol (see [RFC 4918](https://datatracker.ietf.org/doc/html/rfc4918)). It indicates that a method could not be performed because the server cannot store the representation needed to successfully complete the request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/507](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/507) |
| `508` | ``"Loop Detected"`` | ## 508 Loop Detected The HyperText Transfer Protocol (HTTP) **`508 Loop Detected`** response status code may be given in the context of the Web Distributed Authoring and Versioning (WebDAV) protocol. It indicates that the server terminated an operation because it encountered an infinite loop while processing a request with "Depth: infinity". This status indicates that the entire operation failed. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/508](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/508) |
| `510` | ``"Not Extended"`` | ## 510 Not Extended The HyperText Transfer Protocol (HTTP) **`510 Not Extended`** response status code is sent in the context of the HTTP Extension Framework, defined in [RFC 2774](https://datatracker.ietf.org/doc/html/rfc2774). In that specification a client may send a request that contains an extension declaration, that describes the extension to be used. If the server receives such a request, but any described extensions are not supported for the request, then the server responds with the 510 status code. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/510](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/510) |
| `511` | ``"Network Authentication Required"`` | ## 511 Network Authentication Required The HTTP **`511 Network Authentication Required`** response status code indicates that the client needs to authenticate to gain network access. This status is not generated by origin servers, but by intercepting proxies that control access to the network. Network operators sometimes require some authentication, acceptance of terms, or other user interaction before granting access (for example in an internet café or at an airport). They often identify clients who have not done so using their Media Access Control (MAC) addresses. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/511](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/511) |

#### Defined in

[http.ts:3808](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/http.ts#L3808)

___

### status

• `Const` **status**: `Object`

## Hypertext Transfer Protocol (HTTP) response status codes

HTTP response status codes indicate whether a specific HTTP request has been successfully
completed. Responses are grouped in five classes:

1. Informational responses (100–199)
2. Successful responses (200–299)
3. Redirects (300–399)
4. Client errors (400–499)
5. Server errors (500–599)

Doc comments: copyright [MDN
Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor)
under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/)

Documentation from the [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

**`See`**

[https://developer.mozilla.org/en-US/docs/Web/HTTP/Status](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `100` | ``"continue"`` | ## 100 Continue The HTTP **`100 Continue`** informational status response code indicates that everything so far is OK and that the client should continue with the request or ignore it if it is already finished. To have a server check the request's headers, a client must send [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect)`: 100-continue` as a header in its initial request and receive a `100 Continue` status code in response before sending the body. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100) |
| `101` | ``"switchingProtocols"`` | ## 101 Switching Protocols The HTTP **`101 Switching Protocols`** response code indicates a protocol to which the server switches. The protocol is specified in the [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) request header received from a client. The server includes in this response an [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) response header to indicate the protocol it switched to. The process is described in the following article: [Protocol upgrade mechanism](/en-US/docs/Web/HTTP/Protocol_upgrade_mechanism). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101) |
| `102` | ``"processing"`` | ## Processing **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** A WebDAV request may contain many sub-requests involving file operations, requiring a long time to complete the request. This code indicates that the server has received and is processing the request, but no response is available yet. This prevents the client from timing out and assuming the request was lost. |
| `103` | ``"earlyHints"`` | ## 103 Early Hints The HTTP **`103 Early Hints`** [information response](/en-US/docs/Web/HTTP/Status#information_responses) may be sent by a server while it is still preparing a response, with hints about the sites and resources that the server is expecting the final response will link. This allows a browser to [preconnect](/en-US/docs/Web/HTML/Attributes/rel/preconnect) to sites or start [preloading](/en-US/docs/Web/HTML/Attributes/rel/preload) resources even before the server has prepared and sent that final response. The early hint response is primarily intended for use with the [`Link`](/en-US/docs/Web/HTTP/Headers/Link) header, which indicates the resources to be loaded. It may also contain a [`Content-Security-Policy`](/en-US/docs/Web/HTTP/CSP) header that is enforced while processing the early hint. A server might send multiple `103` responses, for example, following a redirect. Browsers only process the first early hint response, and this response must be discarded if the request results in a cross-origin redirect. Preloaded resources from the early hint are effectively pre-pended to the `Document`'s head element, and then followed by the resources loaded in the final response. **Note:** For compatibility reasons [it is recommended](https://www.rfc-editor.org/rfc/rfc8297#section-3) to only send HTTP `103 Early Hints` responses over HTTP/2 or later, unless the client is known to handle informational responses correctly. Most browsers limit support to HTTP/2 or later for this reason. See [browser compatibility](#browser_compatibility) below. Despite this, the examples below use HTTP/1.1-style notation as per usual convention. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103) |
| `200` | ``"ok"`` | ## 200 OK The HTTP **`200 OK`** success status response code indicates that the request has succeeded. A 200 response is cacheable by default. The meaning of a success depends on the HTTP request method: The successful result of a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) or a [`DELETE`](/en-US/docs/Web/HTTP/Methods/DELETE) is often not a `200 OK` but a [`204`](/en-US/docs/Web/HTTP/Status/204) `No Content` (or a [`201`](/en-US/docs/Web/HTTP/Status/201) `Created` when the resource is uploaded for the first time). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200) |
| `201` | ``"created"`` | ## 201 Created The HTTP **`201 Created`** success status response code indicates that the request has succeeded and has led to the creation of a resource. The new resource, or a description and link to the new resource, is effectively created before the response is sent back and the newly created items are returned in the body of the message, located at either the URL of the request, or at the URL in the value of the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. The common use case of this status code is as the result of a [`POST`](/en-US/docs/Web/HTTP/Methods/POST) request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201) |
| `202` | ``"accepted"`` | ## 202 Accepted The HyperText Transfer Protocol (HTTP) **`202 Accepted`** response status code indicates that the request has been accepted for processing, but the processing has not been completed; in fact, processing may not have started yet. The request might or might not eventually be acted upon, as it might be disallowed when processing actually takes place. 202 is non-committal, meaning that there is no way for the HTTP to later send an asynchronous response indicating the outcome of processing the request. It is intended for cases where another process or server handles the request, or for batch processing. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202) |
| `203` | ``"nonAuthoritativeInformation"`` | ## 203 Non-Authoritative Information The HTTP **`203 Non-Authoritative Information`** response status indicates that the request was successful but the enclosed payload has been modified by a transforming [proxy](/en-US/docs/Glossary/Proxy_server) from that of the origin server's [`200`](/en-US/docs/Web/HTTP/Status/200) (`OK`) response. The `203` response is similar to the value [`214`](/en-US/docs/Web/HTTP/Headers/Warning#warning_codes), meaning `Transformation Applied`, of the [`Warning`](/en-US/docs/Web/HTTP/Headers/Warning) header code, which has the additional advantage of being applicable to responses with any status code. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/203](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/203) |
| `204` | ``"noContent"`` | ## 204 No Content The HTTP **`204 No Content`** success status response code indicates that a request has succeeded, but that the client doesn't need to navigate away from its current page. This might be used, for example, when implementing "save and continue editing" functionality for a wiki site. In this case a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) request would be used to save the page, and the `204 No Content` response would be sent to indicate that the editor should not be replaced by some other page. A 204 response is cacheable by default (an [`ETag`](/en-US/docs/Web/HTTP/Headers/ETag) header is included in such a response). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204) |
| `205` | ``"resetContent"`` | ## 205 Reset Content The HTTP **`205 Reset Content`** response status tells the client to reset the document view, so for example to clear the content of a form, reset a canvas state, or to refresh the UI. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205) |
| `206` | ``"partialContent"`` | ## 206 Partial Content The HTTP **`206 Partial Content`** success status response code indicates that the request has succeeded and the body contains the requested ranges of data, as described in the [`Range`](/en-US/docs/Web/HTTP/Headers/Range) header of the request. If there is only one range, the [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) of the whole response is set to the type of the document, and a [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) is provided. If several ranges are sent back, the [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) is set to `multipart/byteranges` and each fragment covers one range, with [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) and [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) describing it. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206) |
| `207` | ``"multiStatus"`` | ## Multi-Status **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The message body that follows is an XML message and can contain a number of separate response codes, depending on how many sub-requests were made. |
| `208` | ``"alreadyReported"`` | ## Already Reported **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The members of a DAV binding have already been enumerated in a preceding part of the (multistatus) response, and are not being included again. |
| `226` | ``"imUsed"`` | ## IM Used **[HTTP Delta encoding](https://datatracker.ietf.org/doc/html/rfc3229)** The server has fulfilled a `GET` request for the resource, and the response is a representation of the result of one or more instance-manipulations applied to the current instance. |
| `300` | ``"multipleChoices"`` | ## 300 Multiple Choices The HTTP **`300 Multiple Choices`** redirect status response code indicates that the request has more than one possible response. The user-agent or the user should choose one of them. As there is no standardized way of choosing one of the responses, this response code is very rarely used. If the server has a preferred choice, it should generate a [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/300](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/300) |
| `301` | ``"movedPermanently"`` | ## 301 Moved Permanently The HyperText Transfer Protocol (HTTP) **`301 Moved Permanently`** redirect status response code indicates that the requested resource has been definitively moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. A browser redirects to the new URL and search engines update their links to the resource. **Note:** Although the [specification](#specifications) requires the method and the body to remain unchanged when the redirection is performed, not all user-agents meet this requirement. Use the `301` code only as a response for [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) methods and use the [`308 Permanent Redirect`](/en-US/docs/Web/HTTP/Status/308) for [`POST`](/en-US/docs/Web/HTTP/Methods/POST) methods instead, as the method change is explicitly prohibited with this status. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301) |
| `302` | ``"found"`` | ## 302 Found The HyperText Transfer Protocol (HTTP) **`302 Found`** redirect status response code indicates that the resource requested has been temporarily moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. A browser redirects to this page but search engines don't update their links to the resource (in 'SEO-speak', it is said that the 'link-juice' is not sent to the new URL). Even if the specification requires the method (and the body) not to be altered when the redirection is performed, not all user-agents conform here - you can still find this type of bugged software out there. It is therefore recommended to set the `302` code only as a response for [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) methods and to use [`307 Temporary Redirect`](/en-US/docs/Web/HTTP/Status/307) instead, as the method change is explicitly prohibited in that case. In the cases where you want the method used to be changed to [`GET`](/en-US/docs/Web/HTTP/Methods/GET), use [`303 See Other`](/en-US/docs/Web/HTTP/Status/303) instead. This is useful when you want to give a response to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) method that is not the uploaded resource but a confirmation message such as: 'you successfully uploaded XYZ'. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302) |
| `303` | ``"seeOther"`` | ## 303 See Other The HyperText Transfer Protocol (HTTP) **`303 See Other`** redirect status response code indicates that the redirects don't link to the requested resource itself, but to another page (such as a confirmation page, a representation of a real-world object — see [HTTP range-14](https://en.wikipedia.org/wiki/HTTPRange-14) — or an upload-progress page). This response code is often sent back as a result of [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) or [`POST`](/en-US/docs/Web/HTTP/Methods/POST). The method used to display this redirected page is always [`GET`](/en-US/docs/Web/HTTP/Methods/GET). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303) |
| `304` | ``"notModified"`` | ## 304 Not Modified The HTTP **`304 Not Modified`** client redirection response code indicates that there is no need to retransmit the requested resources. This response code is sent when the request is a conditional [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) request with an [`If-None-Match`](/en-US/docs/Web/HTTP/Headers/If-None-Match) or an [`If-Modified-Since`](/en-US/docs/Web/HTTP/Headers/If-Modified-Since) header and the condition evaluates to false. It is an implicit redirection to a cached resource that would have resulted in a [`200`](/en-US/docs/Web/HTTP/Status/200) `OK` response if the condition evaluated to true. The response must not contain a body and must include the headers that would have been sent in an equivalent [`200`](/en-US/docs/Web/HTTP/Status/200) `OK` response: [`Cache-Control`](/en-US/docs/Web/HTTP/Headers/Cache-Control), [`Content-Location`](/en-US/docs/Web/HTTP/Headers/Content-Location), [`Date`](/en-US/docs/Web/HTTP/Headers/Date), [`ETag`](/en-US/docs/Web/HTTP/Headers/ETag), [`Expires`](/en-US/docs/Web/HTTP/Headers/Expires), and [`Vary`](/en-US/docs/Web/HTTP/Headers/Vary). **Note:** Many [developer tools' network panels](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html) of browsers create extraneous requests leading to `304` responses, so that access to the local cache is visible to developers. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304) |
| `305` | ``"useProxy"`` | ## Use Proxy The requested resource is available only through a proxy, the address for which is provided in the response. Many HTTP clients (such as Mozilla and Internet Explorer) do not correctly handle responses with this status code, primarily for security reasons. **`Deprecated`** Due to security concerns regarding in-band configuration of a proxy **`Since`** HTTP/1.1 |
| `306` | ``"switchProxy"`` | ## Switch Proxy Originally meant "Subsequent requests should use the specified proxy". **`Deprecated`** No longer used **`Since`** HTTP/1.1 |
| `307` | ``"temporaryRedirect"`` | ## 307 Temporary Redirect [HTTP](/en-US/docs/Glossary/HTTP) **`307 Temporary Redirect`** redirect status response code indicates that the resource requested has been temporarily moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. The method and the body of the original request are reused to perform the redirected request. In the cases where you want the method used to be changed to [`GET`](/en-US/docs/Web/HTTP/Methods/GET), use [`303 See Other`](/en-US/docs/Web/HTTP/Status/303) instead. This is useful when you want to give an answer to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) method that is not the uploaded resources, but a confirmation message (like "You successfully uploaded XYZ"). The only difference between `307` and [`302`](/en-US/docs/Web/HTTP/Status/302) is that `307` guarantees that the method and the body will not be changed when the redirected request is made. With `302`, some old clients were incorrectly changing the method to [`GET`](/en-US/docs/Web/HTTP/Methods/GET): the behavior with non-`GET` methods and `302` is then unpredictable on the Web, whereas the behavior with `307` is predictable. For `GET` requests, their behavior is identical. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307) |
| `308` | ``"permanentRedirect"`` | ## 308 Permanent Redirect The HyperText Transfer Protocol (HTTP) **`308 Permanent Redirect`** redirect status response code indicates that the resource requested has been definitively moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. A browser redirects to this page and search engines update their links to the resource (in 'SEO-speak', it is said that the 'link-juice' is sent to the new URL). The request method and the body will not be altered, whereas [`301`](/en-US/docs/Web/HTTP/Status/301) may incorrectly sometimes be changed to a [`GET`](/en-US/docs/Web/HTTP/Methods/GET) method. **Note:** Some Web applications may use the `308 Permanent Redirect` in a non-standard way and for other purposes. For example, Google Drive uses a `308 Resume Incomplete` response to indicate to the client when an incomplete upload stalled. (See [Perform a resumable download](https://developers.google.com/drive/api/guides/manage-uploads) on Google Drive documentation.) Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308) |
| `400` | ``"badRequest"`` | ## 400 Bad Request The HyperText Transfer Protocol (HTTP) **`400 Bad Request`** response status code indicates that the server cannot or will not process the request due to something that is perceived to be a client error (for example, malformed request syntax, invalid request message framing, or deceptive request routing). **Warning:** The client should not repeat this request without modification. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400) |
| `401` | ``"unauthorized"`` | ## 401 Unauthorized The HyperText Transfer Protocol (HTTP) **`401 Unauthorized`** response status code indicates that the client request has not been completed because it lacks valid authentication credentials for the requested resource. This status code is sent with an HTTP [`WWW-Authenticate`](/en-US/docs/Web/HTTP/Headers/WWW-Authenticate) response header that contains information on how the client can request for the resource again after prompting the user for authentication credentials. This status code is similar to the [`403 Forbidden`](/en-US/docs/Web/HTTP/Status/403) status code, except that in situations resulting in this status code, user authentication can allow access to the resource. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401) |
| `402` | ``"paymentRequired"`` | ## 402 Payment Required **Experimental:** **This is an [experimental technology](/en-US/docs/MDN/Writing_guidelines/Experimental_deprecated_obsolete#experimental)** Check the [Browser compatibility table](#browser_compatibility) carefully before using this in production. The HTTP **`402 Payment Required`** is a nonstandard response status code that is reserved for future use. This status code was created to enable digital cash or (micro) payment systems and would indicate that the requested content is not available until the client makes a payment. Sometimes, this status code indicates that the request cannot be processed until the client makes a payment. However, no standard use convention exists and different entities use it in different contexts. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402) |
| `403` | ``"forbidden"`` | ## 403 Forbidden The HTTP **`403 Forbidden`** response status code indicates that the server understands the request but refuses to authorize it. This status is similar to [`401`](/en-US/docs/Web/HTTP/Status/401), but for the **`403 Forbidden`** status code, re-authenticating makes no difference. The access is tied to the application logic, such as insufficient rights to a resource. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403) |
| `404` | ``"notFound"`` | ## 404 Not Found The HTTP **`404 Not Found`** response status code indicates that the server cannot find the requested resource. Links that lead to a 404 page are often called broken or dead links and can be subject to [link rot](https://en.wikipedia.org/wiki/Link_rot). A 404 status code only indicates that the resource is missing: not whether the absence is temporary or permanent. If a resource is permanently removed, use the [`410`](/en-US/docs/Web/HTTP/Status/410) (Gone) status instead. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) |
| `405` | ``"methodNotAllowed"`` | ## 405 Method Not Allowed The HyperText Transfer Protocol (HTTP) **`405 Method Not Allowed`** response status code indicates that the server knows the request method, but the target resource doesn't support this method. The server **must** generate an **`Allow`** header field in a 405 status code response. The field must contain a list of methods that the target resource currently supports. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405) |
| `406` | ``"notAcceptable"`` | ## 406 Not Acceptable The HyperText Transfer Protocol (HTTP) **`406 Not Acceptable`** client error response code indicates that the server cannot produce a response matching the list of acceptable values defined in the request's proactive [content negotiation](/en-US/docs/Web/HTTP/Content_negotiation) headers, and that the server is unwilling to supply a default representation. Proactive content negotiation headers include: In practice, this error is very rarely used. Instead of responding using this error code, which would be cryptic for the end user and difficult to fix, servers ignore the relevant header and serve an actual page to the user. It is assumed that even if the user won't be completely happy, they will prefer this to an error code. If a server returns such an error status, the body of the message should contain the list of the available representations of the resources, allowing the user to choose among them. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/406](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/406) |
| `407` | ``"proxyAuthenticationRequired"`` | ## 407 Proxy Authentication Required The HTTP **`407 Proxy Authentication Required`** client error status response code indicates that the request has not been applied because it lacks valid authentication credentials for a [proxy server](/en-US/docs/Glossary/Proxy_server) that is between the browser and the server that can access the requested resource. This status is sent with a [`Proxy-Authenticate`](/en-US/docs/Web/HTTP/Headers/Proxy-Authenticate) header that contains information on how to authorize correctly. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/407](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/407) |
| `408` | ``"requestTimeout"`` | ## 408 Request Timeout The HyperText Transfer Protocol (HTTP) **`408 Request Timeout`** response status code means that the server would like to shut down this unused connection. It is sent on an idle connection by some servers, _even without any previous request by the client_. A server should send the "close" [`Connection`](/en-US/docs/Web/HTTP/Headers/Connection) header field in the response, since `408` implies that the server has decided to close the connection rather than continue waiting. This response is used much more since some browsers, like Chrome, Firefox 27+, and IE9, use HTTP pre-connection mechanisms to speed up surfing. **Note:** some servers merely shut down the connection without sending this message. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408) |
| `409` | ``"conflict"`` | ## 409 Conflict The HTTP **`409 Conflict`** response status code indicates a request conflict with the current state of the target resource. Conflicts are most likely to occur in response to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) request. For example, you may get a 409 response when uploading a file that is older than the existing one on the server, resulting in a version control conflict. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409) |
| `410` | ``"gone"`` | ## 410 Gone The HyperText Transfer Protocol (HTTP) **`410 Gone`** client error response code indicates that access to the target resource is no longer available at the origin server and that this condition is likely to be permanent. If you don't know whether this condition is temporary or permanent, a [`404`](/en-US/docs/Web/HTTP/Status/404) status code should be used instead. **Note:** A 410 response is cacheable by default. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410) |
| `411` | ``"lengthRequired"`` | ## 411 Length Required The HyperText Transfer Protocol (HTTP) **`411 Length Required`** client error response code indicates that the server refuses to accept the request without a defined [`Content-Length`](/en-US/docs/Web/HTTP/Headers/Content-Length) header. **Note:** by specification, when sending data in a series of chunks, the `Content-Length` header is omitted and at the beginning of each chunk you need to add the length of the current chunk in hexadecimal format. See [`Transfer-Encoding`](/en-US/docs/Web/HTTP/Headers/Transfer-Encoding) for more details. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/411](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/411) |
| `412` | ``"preconditionFailed"`` | ## 412 Precondition Failed The HyperText Transfer Protocol (HTTP) **`412 Precondition Failed`** client error response code indicates that access to the target resource has been denied. This happens with conditional requests on methods other than [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) when the condition defined by the [`If-Unmodified-Since`](/en-US/docs/Web/HTTP/Headers/If-Unmodified-Since) or [`If-None-Match`](/en-US/docs/Web/HTTP/Headers/If-None-Match) headers is not fulfilled. In that case, the request, usually an upload or a modification of a resource, cannot be made and this error response is sent back. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412) |
| `413` | ``"contentTooLarge"`` | ## 413 Content Too Large The HTTP **`413 Content Too Large`** response status code indicates that the request entity is larger than limits defined by server; the server might close the connection or return a [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header field. Prior to RFC 9110 the response phrase for the status was **`Payload Too Large`**. That name is still widely used. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/413](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/413) |
| `414` | ``"uriTooLong"`` | ## 414 URI Too Long The HTTP **`414 URI Too Long`** response status code indicates that the URI requested by the client is longer than the server is willing to interpret. There are a few rare conditions when this might occur: Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/414](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/414) |
| `415` | ``"unsupportedMediaType"`` | ## 415 Unsupported Media Type The HTTP **`415 Unsupported Media Type`** client error response code indicates that the server refuses to accept the request because the payload format is in an unsupported format. The format problem might be due to the request's indicated [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) or [`Content-Encoding`](/en-US/docs/Web/HTTP/Headers/Content-Encoding), or as a result of inspecting the data directly. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/415](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/415) |
| `416` | ``"rangeNotSatisfiable"`` | ## 416 Range Not Satisfiable The HyperText Transfer Protocol (HTTP) **`416 Range Not Satisfiable`** error response code indicates that a server cannot serve the requested ranges. The most likely reason is that the document doesn't contain such ranges, or that the [`Range`](/en-US/docs/Web/HTTP/Headers/Range) header value, though syntactically correct, doesn't make sense. The `416` response message contains a [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) indicating an unsatisfied range (that is a `'*'`) followed by a `'/'` and the current length of the resource. E.g. `Content-Range: bytes *​/12777` Faced with this error, browsers usually either abort the operation (for example, a download will be considered as non-resumable) or ask for the whole document again. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/416](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/416) |
| `417` | ``"expectationFailed"`` | ## 417 Expectation Failed The HTTP **`417 Expectation Failed`** client error response code indicates that the expectation given in the request's [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect) header could not be met. See the [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect) header for more details. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/417](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/417) |
| `418` | ``"imATeapot"`` | ## 418 I'm a teapot The HTTP **`418 I'm a teapot`** client error response code indicates that the server refuses to brew coffee because it is, permanently, a teapot. A combined coffee/tea pot that is temporarily out of coffee should instead return 503. This error is a reference to Hyper Text Coffee Pot Control Protocol defined in April Fools' jokes in 1998 and 2014. Some websites use this response for requests they do not wish to handle, such as automated queries. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418) |
| `421` | ``"misdirectedRequest"`` | ## Misdirected Request The request was directed at a server that is not able to produce a response. This can be sent by a server that is not configured to produce responses for the combination of scheme and authority that are included in the request URI. |
| `422` | ``"unprocessableContent"`` | ## 422 Unprocessable Content The HyperText Transfer Protocol (HTTP) **`422 Unprocessable Content`** response status code indicates that the server understands the content type of the request entity, and the syntax of the request entity is correct, but it was unable to process the contained instructions. **Warning:** The client should not repeat this request without modification. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422) |
| `423` | ``"locked"`` | ## Locked **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The resource that is being accessed is locked. |
| `424` | ``"failedDependency"`` | ## Failed Dependency **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The request failed due to failure of a previous request. |
| `426` | ``"upgradeRequired"`` | ## 426 Upgrade Required The HTTP **`426 Upgrade Required`** client error response code indicates that the server refuses to perform the request using the current protocol but might be willing to do so after the client upgrades to a different protocol. The server sends an [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) header with this response to indicate the required protocol(s). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/426](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/426) |
| `428` | ``"preconditionRequired"`` | ## 428 Precondition Required The HTTP **`428 Precondition Required`** response status code indicates that the server requires the request to be [conditional](/en-US/docs/Web/HTTP/Conditional_requests). Typically, this means that a required precondition header, such as [`If-Match`](/en-US/docs/Web/HTTP/Headers/If-Match), **is missing**. When a precondition header is **not matching** the server side state, the response should be [`412`](/en-US/docs/Web/HTTP/Status/412) `Precondition Failed`. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/428](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/428) |
| `429` | ``"tooManyRequests"`` | ## 429 Too Many Requests The HTTP **`429 Too Many Requests`** response status code indicates the user has sent too many requests in a given amount of time ("rate limiting"). A [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header might be included to this response indicating how long to wait before making a new request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429) |
| `431` | ``"requestHeaderFieldsTooLarge"`` | ## 431 Request Header Fields Too Large The HTTP **`431 Request Header Fields Too Large`** response status code indicates that the server refuses to process the request because the request's [HTTP headers](/en-US/docs/Web/HTTP/Headers) are too long. The request _may_ be resubmitted after reducing the size of the request headers. 431 can be used when the **total size** of request headers is too large, or when a **single** header field is too large. To help those running into this error, indicate which of the two is the problem in the response body — ideally, also include which headers are too large. This lets users attempt to fix the problem, such as by clearing their cookies. Servers will often produce this status if: Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/431](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/431) |
| `451` | ``"unavailableForLegalReasons"`` | ## 451 Unavailable For Legal Reasons The HyperText Transfer Protocol (HTTP) **`451 Unavailable For Legal Reasons`** client error response code indicates that the user requested a resource that is not available due to legal reasons, such as a web page for which a legal action has been issued. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/451](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/451) |
| `500` | ``"internalServerError"`` | ## 500 Internal Server Error The HyperText Transfer Protocol (HTTP) **`500 Internal Server Error`** server error response code indicates that the server encountered an unexpected condition that prevented it from fulfilling the request. This error response is a generic "catch-all" response. Usually, this indicates the server cannot find a better 5xx error code to response. Sometimes, server administrators log error responses like the 500 status code with more details about the request to prevent the error from happening again in the future. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) |
| `501` | ``"notImplemented"`` | ## 501 Not Implemented The HyperText Transfer Protocol (HTTP) **`501 Not Implemented`** server error response code means that **the server does not support the functionality required to fulfill the request**. This status can also send a [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header, telling the requester when to check back to see if the functionality is supported by then. `501` is the appropriate response when the server does not recognize the request method and is incapable of supporting it for any resource. The only methods that servers are required to support (and therefore that must not return `501`) are [`GET`](/en-US/docs/Web/HTTP/Methods/GET) and [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD). If the server _does_ recognize the method, but intentionally does not support it, the appropriate response is [`405 Method Not Allowed`](/en-US/docs/Web/HTTP/Status/405). **Note:** Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/501](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/501) |
| `502` | ``"badGateway"`` | ## 502 Bad Gateway The HyperText Transfer Protocol (HTTP) **`502 Bad Gateway`** server error response code indicates that the server, while acting as a gateway or proxy, received an invalid response from the upstream server. **Note:** A [Gateway](https://en.wikipedia.org/wiki/Gateway_(telecommunications)) might refer to different things in networking and a 502 error is usually not something you can fix, but requires a fix by the web server or the proxies you are trying to get access through. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/502](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/502) |
| `503` | ``"serviceUnavailable"`` | ## 503 Service Unavailable The HyperText Transfer Protocol (HTTP) **`503 Service Unavailable`** server error response code indicates that the server is not ready to handle the request. Common causes are a server that is down for maintenance or that is overloaded. This response should be used for temporary conditions and the [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) HTTP header should, if possible, contain the estimated time for the recovery of the service. **Note:** together with this response, a user-friendly page explaining the problem should be sent. Caching-related headers that are sent along with this response should be taken care of, as a 503 status is often a temporary condition and responses shouldn't usually be cached. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503) |
| `504` | ``"gatewayTimeout"`` | ## 504 Gateway Timeout The HyperText Transfer Protocol (HTTP) **`504 Gateway Timeout`** server error response code indicates that the server, while acting as a gateway or proxy, did not get a response in time from the upstream server that it needed in order to complete the request. **Note:** A [Gateway](https://en.wikipedia.org/wiki/Gateway_(telecommunications)) might refer to different things in networking and a 504 error is usually not something you can fix, but requires a fix by the web server or the proxies you are trying to get access through. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504) |
| `505` | ``"httpVersionNotSupported"`` | ## 505 HTTP Version Not Supported The HyperText Transfer Protocol (HTTP) **`505 HTTP Version Not Supported`** response status code indicates that the HTTP version used in the request is not supported by the server. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/505](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/505) |
| `506` | ``"variantAlsoNegotiates"`` | ## 506 Variant Also Negotiates The HyperText Transfer Protocol (HTTP) **`506 Variant Also Negotiates`** response status code may be given in the context of Transparent Content Negotiation (see [RFC 2295](https://datatracker.ietf.org/doc/html/rfc2295)). This protocol enables a client to retrieve the best variant of a given resource, where the server supports multiple variants. The **`Variant Also Negotiates`** status code indicates an internal server configuration error in which the chosen variant is itself configured to engage in content negotiation, so is not a proper negotiation endpoint. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/506](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/506) |
| `507` | ``"insufficientStorage"`` | ## 507 Insufficient Storage The HyperText Transfer Protocol (HTTP) **`507 Insufficient Storage`** response status code may be given in the context of the Web Distributed Authoring and Versioning (WebDAV) protocol (see [RFC 4918](https://datatracker.ietf.org/doc/html/rfc4918)). It indicates that a method could not be performed because the server cannot store the representation needed to successfully complete the request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/507](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/507) |
| `508` | ``"loopDetected"`` | ## 508 Loop Detected The HyperText Transfer Protocol (HTTP) **`508 Loop Detected`** response status code may be given in the context of the Web Distributed Authoring and Versioning (WebDAV) protocol. It indicates that the server terminated an operation because it encountered an infinite loop while processing a request with "Depth: infinity". This status indicates that the entire operation failed. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/508](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/508) |
| `510` | ``"notExtended"`` | ## 510 Not Extended The HyperText Transfer Protocol (HTTP) **`510 Not Extended`** response status code is sent in the context of the HTTP Extension Framework, defined in [RFC 2774](https://datatracker.ietf.org/doc/html/rfc2774). In that specification a client may send a request that contains an extension declaration, that describes the extension to be used. If the server receives such a request, but any described extensions are not supported for the request, then the server responds with the 510 status code. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/510](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/510) |
| `511` | ``"networkAuthenticationRequired"`` | ## 511 Network Authentication Required The HTTP **`511 Network Authentication Required`** response status code indicates that the client needs to authenticate to gain network access. This status is not generated by origin servers, but by intercepting proxies that control access to the network. Network operators sometimes require some authentication, acceptance of terms, or other user interaction before granting access (for example in an internet café or at an airport). They often identify clients who have not done so using their Media Access Control (MAC) addresses. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/511](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/511) |
| `accepted` | ``202`` | ## 202 Accepted The HyperText Transfer Protocol (HTTP) **`202 Accepted`** response status code indicates that the request has been accepted for processing, but the processing has not been completed; in fact, processing may not have started yet. The request might or might not eventually be acted upon, as it might be disallowed when processing actually takes place. 202 is non-committal, meaning that there is no way for the HTTP to later send an asynchronous response indicating the outcome of processing the request. It is intended for cases where another process or server handles the request, or for batch processing. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202) |
| `alreadyReported` | ``208`` | ## Already Reported **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The members of a DAV binding have already been enumerated in a preceding part of the (multistatus) response, and are not being included again. |
| `badGateway` | ``502`` | ## 502 Bad Gateway The HyperText Transfer Protocol (HTTP) **`502 Bad Gateway`** server error response code indicates that the server, while acting as a gateway or proxy, received an invalid response from the upstream server. **Note:** A [Gateway](https://en.wikipedia.org/wiki/Gateway_(telecommunications)) might refer to different things in networking and a 502 error is usually not something you can fix, but requires a fix by the web server or the proxies you are trying to get access through. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/502](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/502) |
| `badRequest` | ``400`` | ## 400 Bad Request The HyperText Transfer Protocol (HTTP) **`400 Bad Request`** response status code indicates that the server cannot or will not process the request due to something that is perceived to be a client error (for example, malformed request syntax, invalid request message framing, or deceptive request routing). **Warning:** The client should not repeat this request without modification. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400) |
| `conflict` | ``409`` | ## 409 Conflict The HTTP **`409 Conflict`** response status code indicates a request conflict with the current state of the target resource. Conflicts are most likely to occur in response to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) request. For example, you may get a 409 response when uploading a file that is older than the existing one on the server, resulting in a version control conflict. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409) |
| `contentTooLarge` | ``413`` | ## 413 Content Too Large The HTTP **`413 Content Too Large`** response status code indicates that the request entity is larger than limits defined by server; the server might close the connection or return a [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header field. Prior to RFC 9110 the response phrase for the status was **`Payload Too Large`**. That name is still widely used. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/413](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/413) |
| `continue` | ``100`` | ## 100 Continue The HTTP **`100 Continue`** informational status response code indicates that everything so far is OK and that the client should continue with the request or ignore it if it is already finished. To have a server check the request's headers, a client must send [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect)`: 100-continue` as a header in its initial request and receive a `100 Continue` status code in response before sending the body. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100) |
| `created` | ``201`` | ## 201 Created The HTTP **`201 Created`** success status response code indicates that the request has succeeded and has led to the creation of a resource. The new resource, or a description and link to the new resource, is effectively created before the response is sent back and the newly created items are returned in the body of the message, located at either the URL of the request, or at the URL in the value of the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. The common use case of this status code is as the result of a [`POST`](/en-US/docs/Web/HTTP/Methods/POST) request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201) |
| `earlyHints` | ``103`` | ## 103 Early Hints The HTTP **`103 Early Hints`** [information response](/en-US/docs/Web/HTTP/Status#information_responses) may be sent by a server while it is still preparing a response, with hints about the sites and resources that the server is expecting the final response will link. This allows a browser to [preconnect](/en-US/docs/Web/HTML/Attributes/rel/preconnect) to sites or start [preloading](/en-US/docs/Web/HTML/Attributes/rel/preload) resources even before the server has prepared and sent that final response. The early hint response is primarily intended for use with the [`Link`](/en-US/docs/Web/HTTP/Headers/Link) header, which indicates the resources to be loaded. It may also contain a [`Content-Security-Policy`](/en-US/docs/Web/HTTP/CSP) header that is enforced while processing the early hint. A server might send multiple `103` responses, for example, following a redirect. Browsers only process the first early hint response, and this response must be discarded if the request results in a cross-origin redirect. Preloaded resources from the early hint are effectively pre-pended to the `Document`'s head element, and then followed by the resources loaded in the final response. **Note:** For compatibility reasons [it is recommended](https://www.rfc-editor.org/rfc/rfc8297#section-3) to only send HTTP `103 Early Hints` responses over HTTP/2 or later, unless the client is known to handle informational responses correctly. Most browsers limit support to HTTP/2 or later for this reason. See [browser compatibility](#browser_compatibility) below. Despite this, the examples below use HTTP/1.1-style notation as per usual convention. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103) |
| `expectationFailed` | ``417`` | ## 417 Expectation Failed The HTTP **`417 Expectation Failed`** client error response code indicates that the expectation given in the request's [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect) header could not be met. See the [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect) header for more details. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/417](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/417) |
| `failedDependency` | ``424`` | ## Failed Dependency **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The request failed due to failure of a previous request. |
| `forbidden` | ``403`` | ## 403 Forbidden The HTTP **`403 Forbidden`** response status code indicates that the server understands the request but refuses to authorize it. This status is similar to [`401`](/en-US/docs/Web/HTTP/Status/401), but for the **`403 Forbidden`** status code, re-authenticating makes no difference. The access is tied to the application logic, such as insufficient rights to a resource. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403) |
| `found` | ``302`` | ## 302 Found The HyperText Transfer Protocol (HTTP) **`302 Found`** redirect status response code indicates that the resource requested has been temporarily moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. A browser redirects to this page but search engines don't update their links to the resource (in 'SEO-speak', it is said that the 'link-juice' is not sent to the new URL). Even if the specification requires the method (and the body) not to be altered when the redirection is performed, not all user-agents conform here - you can still find this type of bugged software out there. It is therefore recommended to set the `302` code only as a response for [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) methods and to use [`307 Temporary Redirect`](/en-US/docs/Web/HTTP/Status/307) instead, as the method change is explicitly prohibited in that case. In the cases where you want the method used to be changed to [`GET`](/en-US/docs/Web/HTTP/Methods/GET), use [`303 See Other`](/en-US/docs/Web/HTTP/Status/303) instead. This is useful when you want to give a response to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) method that is not the uploaded resource but a confirmation message such as: 'you successfully uploaded XYZ'. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302) |
| `gatewayTimeout` | ``504`` | ## 504 Gateway Timeout The HyperText Transfer Protocol (HTTP) **`504 Gateway Timeout`** server error response code indicates that the server, while acting as a gateway or proxy, did not get a response in time from the upstream server that it needed in order to complete the request. **Note:** A [Gateway](https://en.wikipedia.org/wiki/Gateway_(telecommunications)) might refer to different things in networking and a 504 error is usually not something you can fix, but requires a fix by the web server or the proxies you are trying to get access through. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504) |
| `gone` | ``410`` | ## 410 Gone The HyperText Transfer Protocol (HTTP) **`410 Gone`** client error response code indicates that access to the target resource is no longer available at the origin server and that this condition is likely to be permanent. If you don't know whether this condition is temporary or permanent, a [`404`](/en-US/docs/Web/HTTP/Status/404) status code should be used instead. **Note:** A 410 response is cacheable by default. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410) |
| `httpVersionNotSupported` | ``505`` | ## 505 HTTP Version Not Supported The HyperText Transfer Protocol (HTTP) **`505 HTTP Version Not Supported`** response status code indicates that the HTTP version used in the request is not supported by the server. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/505](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/505) |
| `imATeapot` | ``418`` | ## 418 I'm a teapot The HTTP **`418 I'm a teapot`** client error response code indicates that the server refuses to brew coffee because it is, permanently, a teapot. A combined coffee/tea pot that is temporarily out of coffee should instead return 503. This error is a reference to Hyper Text Coffee Pot Control Protocol defined in April Fools' jokes in 1998 and 2014. Some websites use this response for requests they do not wish to handle, such as automated queries. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418) |
| `imUsed` | ``226`` | ## IM Used **[HTTP Delta encoding](https://datatracker.ietf.org/doc/html/rfc3229)** The server has fulfilled a `GET` request for the resource, and the response is a representation of the result of one or more instance-manipulations applied to the current instance. |
| `insufficientStorage` | ``507`` | ## 507 Insufficient Storage The HyperText Transfer Protocol (HTTP) **`507 Insufficient Storage`** response status code may be given in the context of the Web Distributed Authoring and Versioning (WebDAV) protocol (see [RFC 4918](https://datatracker.ietf.org/doc/html/rfc4918)). It indicates that a method could not be performed because the server cannot store the representation needed to successfully complete the request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/507](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/507) |
| `internalError` | ``500`` | ## 500 Internal Server Error The HyperText Transfer Protocol (HTTP) **`500 Internal Server Error`** server error response code indicates that the server encountered an unexpected condition that prevented it from fulfilling the request. This error response is a generic "catch-all" response. Usually, this indicates the server cannot find a better 5xx error code to response. Sometimes, server administrators log error responses like the 500 status code with more details about the request to prevent the error from happening again in the future. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) |
| `internalServerError` | ``500`` | ## 500 Internal Server Error The HyperText Transfer Protocol (HTTP) **`500 Internal Server Error`** server error response code indicates that the server encountered an unexpected condition that prevented it from fulfilling the request. This error response is a generic "catch-all" response. Usually, this indicates the server cannot find a better 5xx error code to response. Sometimes, server administrators log error responses like the 500 status code with more details about the request to prevent the error from happening again in the future. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) |
| `lengthRequired` | ``411`` | ## 411 Length Required The HyperText Transfer Protocol (HTTP) **`411 Length Required`** client error response code indicates that the server refuses to accept the request without a defined [`Content-Length`](/en-US/docs/Web/HTTP/Headers/Content-Length) header. **Note:** by specification, when sending data in a series of chunks, the `Content-Length` header is omitted and at the beginning of each chunk you need to add the length of the current chunk in hexadecimal format. See [`Transfer-Encoding`](/en-US/docs/Web/HTTP/Headers/Transfer-Encoding) for more details. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/411](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/411) |
| `locked` | ``423`` | ## Locked **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The resource that is being accessed is locked. |
| `loopDetected` | ``508`` | ## 508 Loop Detected The HyperText Transfer Protocol (HTTP) **`508 Loop Detected`** response status code may be given in the context of the Web Distributed Authoring and Versioning (WebDAV) protocol. It indicates that the server terminated an operation because it encountered an infinite loop while processing a request with "Depth: infinity". This status indicates that the entire operation failed. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/508](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/508) |
| `methodNotAllowed` | ``405`` | ## 405 Method Not Allowed The HyperText Transfer Protocol (HTTP) **`405 Method Not Allowed`** response status code indicates that the server knows the request method, but the target resource doesn't support this method. The server **must** generate an **`Allow`** header field in a 405 status code response. The field must contain a list of methods that the target resource currently supports. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405) |
| `misdirectedRequest` | ``421`` | ## Misdirected Request The request was directed at a server that is not able to produce a response. This can be sent by a server that is not configured to produce responses for the combination of scheme and authority that are included in the request URI. |
| `movedPermanently` | ``301`` | ## 301 Moved Permanently The HyperText Transfer Protocol (HTTP) **`301 Moved Permanently`** redirect status response code indicates that the requested resource has been definitively moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. A browser redirects to the new URL and search engines update their links to the resource. **Note:** Although the [specification](#specifications) requires the method and the body to remain unchanged when the redirection is performed, not all user-agents meet this requirement. Use the `301` code only as a response for [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) methods and use the [`308 Permanent Redirect`](/en-US/docs/Web/HTTP/Status/308) for [`POST`](/en-US/docs/Web/HTTP/Methods/POST) methods instead, as the method change is explicitly prohibited with this status. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301) |
| `multiStatus` | ``207`` | ## Multi-Status **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** The message body that follows is an XML message and can contain a number of separate response codes, depending on how many sub-requests were made. |
| `multipleChoices` | ``300`` | ## 300 Multiple Choices The HTTP **`300 Multiple Choices`** redirect status response code indicates that the request has more than one possible response. The user-agent or the user should choose one of them. As there is no standardized way of choosing one of the responses, this response code is very rarely used. If the server has a preferred choice, it should generate a [`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/300](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/300) |
| `networkAuthenticationRequired` | ``511`` | ## 511 Network Authentication Required The HTTP **`511 Network Authentication Required`** response status code indicates that the client needs to authenticate to gain network access. This status is not generated by origin servers, but by intercepting proxies that control access to the network. Network operators sometimes require some authentication, acceptance of terms, or other user interaction before granting access (for example in an internet café or at an airport). They often identify clients who have not done so using their Media Access Control (MAC) addresses. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/511](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/511) |
| `noContent` | ``204`` | ## 204 No Content The HTTP **`204 No Content`** success status response code indicates that a request has succeeded, but that the client doesn't need to navigate away from its current page. This might be used, for example, when implementing "save and continue editing" functionality for a wiki site. In this case a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) request would be used to save the page, and the `204 No Content` response would be sent to indicate that the editor should not be replaced by some other page. A 204 response is cacheable by default (an [`ETag`](/en-US/docs/Web/HTTP/Headers/ETag) header is included in such a response). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204) |
| `nonAuthoritativeInformation` | ``203`` | ## 203 Non-Authoritative Information The HTTP **`203 Non-Authoritative Information`** response status indicates that the request was successful but the enclosed payload has been modified by a transforming [proxy](/en-US/docs/Glossary/Proxy_server) from that of the origin server's [`200`](/en-US/docs/Web/HTTP/Status/200) (`OK`) response. The `203` response is similar to the value [`214`](/en-US/docs/Web/HTTP/Headers/Warning#warning_codes), meaning `Transformation Applied`, of the [`Warning`](/en-US/docs/Web/HTTP/Headers/Warning) header code, which has the additional advantage of being applicable to responses with any status code. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/203](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/203) |
| `notAcceptable` | ``406`` | ## 406 Not Acceptable The HyperText Transfer Protocol (HTTP) **`406 Not Acceptable`** client error response code indicates that the server cannot produce a response matching the list of acceptable values defined in the request's proactive [content negotiation](/en-US/docs/Web/HTTP/Content_negotiation) headers, and that the server is unwilling to supply a default representation. Proactive content negotiation headers include: In practice, this error is very rarely used. Instead of responding using this error code, which would be cryptic for the end user and difficult to fix, servers ignore the relevant header and serve an actual page to the user. It is assumed that even if the user won't be completely happy, they will prefer this to an error code. If a server returns such an error status, the body of the message should contain the list of the available representations of the resources, allowing the user to choose among them. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/406](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/406) |
| `notExtended` | ``510`` | ## 510 Not Extended The HyperText Transfer Protocol (HTTP) **`510 Not Extended`** response status code is sent in the context of the HTTP Extension Framework, defined in [RFC 2774](https://datatracker.ietf.org/doc/html/rfc2774). In that specification a client may send a request that contains an extension declaration, that describes the extension to be used. If the server receives such a request, but any described extensions are not supported for the request, then the server responds with the 510 status code. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/510](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/510) |
| `notFound` | ``404`` | ## 404 Not Found The HTTP **`404 Not Found`** response status code indicates that the server cannot find the requested resource. Links that lead to a 404 page are often called broken or dead links and can be subject to [link rot](https://en.wikipedia.org/wiki/Link_rot). A 404 status code only indicates that the resource is missing: not whether the absence is temporary or permanent. If a resource is permanently removed, use the [`410`](/en-US/docs/Web/HTTP/Status/410) (Gone) status instead. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) |
| `notImplemented` | ``501`` | ## 501 Not Implemented The HyperText Transfer Protocol (HTTP) **`501 Not Implemented`** server error response code means that **the server does not support the functionality required to fulfill the request**. This status can also send a [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header, telling the requester when to check back to see if the functionality is supported by then. `501` is the appropriate response when the server does not recognize the request method and is incapable of supporting it for any resource. The only methods that servers are required to support (and therefore that must not return `501`) are [`GET`](/en-US/docs/Web/HTTP/Methods/GET) and [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD). If the server _does_ recognize the method, but intentionally does not support it, the appropriate response is [`405 Method Not Allowed`](/en-US/docs/Web/HTTP/Status/405). **Note:** Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/501](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/501) |
| `notModified` | ``304`` | ## 304 Not Modified The HTTP **`304 Not Modified`** client redirection response code indicates that there is no need to retransmit the requested resources. This response code is sent when the request is a conditional [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) request with an [`If-None-Match`](/en-US/docs/Web/HTTP/Headers/If-None-Match) or an [`If-Modified-Since`](/en-US/docs/Web/HTTP/Headers/If-Modified-Since) header and the condition evaluates to false. It is an implicit redirection to a cached resource that would have resulted in a [`200`](/en-US/docs/Web/HTTP/Status/200) `OK` response if the condition evaluated to true. The response must not contain a body and must include the headers that would have been sent in an equivalent [`200`](/en-US/docs/Web/HTTP/Status/200) `OK` response: [`Cache-Control`](/en-US/docs/Web/HTTP/Headers/Cache-Control), [`Content-Location`](/en-US/docs/Web/HTTP/Headers/Content-Location), [`Date`](/en-US/docs/Web/HTTP/Headers/Date), [`ETag`](/en-US/docs/Web/HTTP/Headers/ETag), [`Expires`](/en-US/docs/Web/HTTP/Headers/Expires), and [`Vary`](/en-US/docs/Web/HTTP/Headers/Vary). **Note:** Many [developer tools' network panels](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html) of browsers create extraneous requests leading to `304` responses, so that access to the local cache is visible to developers. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304) |
| `ok` | ``200`` | ## 200 OK The HTTP **`200 OK`** success status response code indicates that the request has succeeded. A 200 response is cacheable by default. The meaning of a success depends on the HTTP request method: The successful result of a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) or a [`DELETE`](/en-US/docs/Web/HTTP/Methods/DELETE) is often not a `200 OK` but a [`204`](/en-US/docs/Web/HTTP/Status/204) `No Content` (or a [`201`](/en-US/docs/Web/HTTP/Status/201) `Created` when the resource is uploaded for the first time). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200) |
| `partialContent` | ``206`` | ## 206 Partial Content The HTTP **`206 Partial Content`** success status response code indicates that the request has succeeded and the body contains the requested ranges of data, as described in the [`Range`](/en-US/docs/Web/HTTP/Headers/Range) header of the request. If there is only one range, the [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) of the whole response is set to the type of the document, and a [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) is provided. If several ranges are sent back, the [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) is set to `multipart/byteranges` and each fragment covers one range, with [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) and [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) describing it. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206) |
| `paymentRequired` | ``402`` | ## 402 Payment Required **Experimental:** **This is an [experimental technology](/en-US/docs/MDN/Writing_guidelines/Experimental_deprecated_obsolete#experimental)** Check the [Browser compatibility table](#browser_compatibility) carefully before using this in production. The HTTP **`402 Payment Required`** is a nonstandard response status code that is reserved for future use. This status code was created to enable digital cash or (micro) payment systems and would indicate that the requested content is not available until the client makes a payment. Sometimes, this status code indicates that the request cannot be processed until the client makes a payment. However, no standard use convention exists and different entities use it in different contexts. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402) |
| `permanentRedirect` | ``308`` | ## 308 Permanent Redirect The HyperText Transfer Protocol (HTTP) **`308 Permanent Redirect`** redirect status response code indicates that the resource requested has been definitively moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. A browser redirects to this page and search engines update their links to the resource (in 'SEO-speak', it is said that the 'link-juice' is sent to the new URL). The request method and the body will not be altered, whereas [`301`](/en-US/docs/Web/HTTP/Status/301) may incorrectly sometimes be changed to a [`GET`](/en-US/docs/Web/HTTP/Methods/GET) method. **Note:** Some Web applications may use the `308 Permanent Redirect` in a non-standard way and for other purposes. For example, Google Drive uses a `308 Resume Incomplete` response to indicate to the client when an incomplete upload stalled. (See [Perform a resumable download](https://developers.google.com/drive/api/guides/manage-uploads) on Google Drive documentation.) Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308) |
| `preconditionFailed` | ``412`` | ## 412 Precondition Failed The HyperText Transfer Protocol (HTTP) **`412 Precondition Failed`** client error response code indicates that access to the target resource has been denied. This happens with conditional requests on methods other than [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) when the condition defined by the [`If-Unmodified-Since`](/en-US/docs/Web/HTTP/Headers/If-Unmodified-Since) or [`If-None-Match`](/en-US/docs/Web/HTTP/Headers/If-None-Match) headers is not fulfilled. In that case, the request, usually an upload or a modification of a resource, cannot be made and this error response is sent back. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412) |
| `preconditionRequired` | ``428`` | ## 428 Precondition Required The HTTP **`428 Precondition Required`** response status code indicates that the server requires the request to be [conditional](/en-US/docs/Web/HTTP/Conditional_requests). Typically, this means that a required precondition header, such as [`If-Match`](/en-US/docs/Web/HTTP/Headers/If-Match), **is missing**. When a precondition header is **not matching** the server side state, the response should be [`412`](/en-US/docs/Web/HTTP/Status/412) `Precondition Failed`. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/428](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/428) |
| `processing` | ``102`` | ## Processing **[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)** A WebDAV request may contain many sub-requests involving file operations, requiring a long time to complete the request. This code indicates that the server has received and is processing the request, but no response is available yet. This prevents the client from timing out and assuming the request was lost. |
| `proxyAuthenticationRequired` | ``407`` | ## 407 Proxy Authentication Required The HTTP **`407 Proxy Authentication Required`** client error status response code indicates that the request has not been applied because it lacks valid authentication credentials for a [proxy server](/en-US/docs/Glossary/Proxy_server) that is between the browser and the server that can access the requested resource. This status is sent with a [`Proxy-Authenticate`](/en-US/docs/Web/HTTP/Headers/Proxy-Authenticate) header that contains information on how to authorize correctly. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/407](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/407) |
| `rangeNotSatisfiable` | ``416`` | ## 416 Range Not Satisfiable The HyperText Transfer Protocol (HTTP) **`416 Range Not Satisfiable`** error response code indicates that a server cannot serve the requested ranges. The most likely reason is that the document doesn't contain such ranges, or that the [`Range`](/en-US/docs/Web/HTTP/Headers/Range) header value, though syntactically correct, doesn't make sense. The `416` response message contains a [`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) indicating an unsatisfied range (that is a `'*'`) followed by a `'/'` and the current length of the resource. E.g. `Content-Range: bytes *​/12777` Faced with this error, browsers usually either abort the operation (for example, a download will be considered as non-resumable) or ask for the whole document again. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/416](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/416) |
| `requestHeaderFieldsTooLarge` | ``431`` | ## 431 Request Header Fields Too Large The HTTP **`431 Request Header Fields Too Large`** response status code indicates that the server refuses to process the request because the request's [HTTP headers](/en-US/docs/Web/HTTP/Headers) are too long. The request _may_ be resubmitted after reducing the size of the request headers. 431 can be used when the **total size** of request headers is too large, or when a **single** header field is too large. To help those running into this error, indicate which of the two is the problem in the response body — ideally, also include which headers are too large. This lets users attempt to fix the problem, such as by clearing their cookies. Servers will often produce this status if: Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/431](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/431) |
| `requestTimeout` | ``408`` | ## 408 Request Timeout The HyperText Transfer Protocol (HTTP) **`408 Request Timeout`** response status code means that the server would like to shut down this unused connection. It is sent on an idle connection by some servers, _even without any previous request by the client_. A server should send the "close" [`Connection`](/en-US/docs/Web/HTTP/Headers/Connection) header field in the response, since `408` implies that the server has decided to close the connection rather than continue waiting. This response is used much more since some browsers, like Chrome, Firefox 27+, and IE9, use HTTP pre-connection mechanisms to speed up surfing. **Note:** some servers merely shut down the connection without sending this message. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408) |
| `resetContent` | ``205`` | ## 205 Reset Content The HTTP **`205 Reset Content`** response status tells the client to reset the document view, so for example to clear the content of a form, reset a canvas state, or to refresh the UI. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205) |
| `seeOther` | ``303`` | ## 303 See Other The HyperText Transfer Protocol (HTTP) **`303 See Other`** redirect status response code indicates that the redirects don't link to the requested resource itself, but to another page (such as a confirmation page, a representation of a real-world object — see [HTTP range-14](https://en.wikipedia.org/wiki/HTTPRange-14) — or an upload-progress page). This response code is often sent back as a result of [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) or [`POST`](/en-US/docs/Web/HTTP/Methods/POST). The method used to display this redirected page is always [`GET`](/en-US/docs/Web/HTTP/Methods/GET). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303) |
| `serviceUnavailable` | ``503`` | ## 503 Service Unavailable The HyperText Transfer Protocol (HTTP) **`503 Service Unavailable`** server error response code indicates that the server is not ready to handle the request. Common causes are a server that is down for maintenance or that is overloaded. This response should be used for temporary conditions and the [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) HTTP header should, if possible, contain the estimated time for the recovery of the service. **Note:** together with this response, a user-friendly page explaining the problem should be sent. Caching-related headers that are sent along with this response should be taken care of, as a 503 status is often a temporary condition and responses shouldn't usually be cached. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503) |
| `switchProxy` | ``306`` | ## Switch Proxy Originally meant "Subsequent requests should use the specified proxy". **`Deprecated`** No longer used **`Since`** HTTP/1.1 |
| `switchingProtocols` | ``101`` | ## 101 Switching Protocols The HTTP **`101 Switching Protocols`** response code indicates a protocol to which the server switches. The protocol is specified in the [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) request header received from a client. The server includes in this response an [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) response header to indicate the protocol it switched to. The process is described in the following article: [Protocol upgrade mechanism](/en-US/docs/Web/HTTP/Protocol_upgrade_mechanism). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101) |
| `temporaryRedirect` | ``307`` | ## 307 Temporary Redirect [HTTP](/en-US/docs/Glossary/HTTP) **`307 Temporary Redirect`** redirect status response code indicates that the resource requested has been temporarily moved to the URL given by the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. The method and the body of the original request are reused to perform the redirected request. In the cases where you want the method used to be changed to [`GET`](/en-US/docs/Web/HTTP/Methods/GET), use [`303 See Other`](/en-US/docs/Web/HTTP/Status/303) instead. This is useful when you want to give an answer to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) method that is not the uploaded resources, but a confirmation message (like "You successfully uploaded XYZ"). The only difference between `307` and [`302`](/en-US/docs/Web/HTTP/Status/302) is that `307` guarantees that the method and the body will not be changed when the redirected request is made. With `302`, some old clients were incorrectly changing the method to [`GET`](/en-US/docs/Web/HTTP/Methods/GET): the behavior with non-`GET` methods and `302` is then unpredictable on the Web, whereas the behavior with `307` is predictable. For `GET` requests, their behavior is identical. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307) |
| `tooManyRequests` | ``429`` | ## 429 Too Many Requests The HTTP **`429 Too Many Requests`** response status code indicates the user has sent too many requests in a given amount of time ("rate limiting"). A [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header might be included to this response indicating how long to wait before making a new request. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429) |
| `unauthorized` | ``401`` | ## 401 Unauthorized The HyperText Transfer Protocol (HTTP) **`401 Unauthorized`** response status code indicates that the client request has not been completed because it lacks valid authentication credentials for the requested resource. This status code is sent with an HTTP [`WWW-Authenticate`](/en-US/docs/Web/HTTP/Headers/WWW-Authenticate) response header that contains information on how the client can request for the resource again after prompting the user for authentication credentials. This status code is similar to the [`403 Forbidden`](/en-US/docs/Web/HTTP/Status/403) status code, except that in situations resulting in this status code, user authentication can allow access to the resource. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401) |
| `unavailableForLegalReasons` | ``451`` | ## 451 Unavailable For Legal Reasons The HyperText Transfer Protocol (HTTP) **`451 Unavailable For Legal Reasons`** client error response code indicates that the user requested a resource that is not available due to legal reasons, such as a web page for which a legal action has been issued. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/451](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/451) |
| `unprocessableContent` | ``422`` | ## 422 Unprocessable Content The HyperText Transfer Protocol (HTTP) **`422 Unprocessable Content`** response status code indicates that the server understands the content type of the request entity, and the syntax of the request entity is correct, but it was unable to process the contained instructions. **Warning:** The client should not repeat this request without modification. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422) |
| `unsupportedMediaType` | ``415`` | ## 415 Unsupported Media Type The HTTP **`415 Unsupported Media Type`** client error response code indicates that the server refuses to accept the request because the payload format is in an unsupported format. The format problem might be due to the request's indicated [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) or [`Content-Encoding`](/en-US/docs/Web/HTTP/Headers/Content-Encoding), or as a result of inspecting the data directly. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/415](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/415) |
| `upgradeRequired` | ``426`` | ## 426 Upgrade Required The HTTP **`426 Upgrade Required`** client error response code indicates that the server refuses to perform the request using the current protocol but might be willing to do so after the client upgrades to a different protocol. The server sends an [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) header with this response to indicate the required protocol(s). Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/426](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/426) |
| `uriTooLong` | ``414`` | ## 414 URI Too Long The HTTP **`414 URI Too Long`** response status code indicates that the URI requested by the client is longer than the server is willing to interpret. There are a few rare conditions when this might occur: Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/414](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/414) |
| `useProxy` | ``305`` | ## Use Proxy The requested resource is available only through a proxy, the address for which is provided in the response. Many HTTP clients (such as Mozilla and Internet Explorer) do not correctly handle responses with this status code, primarily for security reasons. **`Deprecated`** Due to security concerns regarding in-band configuration of a proxy **`Since`** HTTP/1.1 |
| `variantAlsoNegotiates` | ``506`` | ## 506 Variant Also Negotiates The HyperText Transfer Protocol (HTTP) **`506 Variant Also Negotiates`** response status code may be given in the context of Transparent Content Negotiation (see [RFC 2295](https://datatracker.ietf.org/doc/html/rfc2295)). This protocol enables a client to retrieve the best variant of a given resource, where the server supports multiple variants. The **`Variant Also Negotiates`** status code indicates an internal server configuration error in which the chosen variant is itself configured to engage in content negotiation, so is not a proper negotiation endpoint. Documentation: copyright [MDN Contributors](https://developer.mozilla.org/en-US/docs/MDN/Community/Roles_teams#contributor) under [CC-BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) **`See`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/506](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/506) |

#### Defined in

[http.ts:1310](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/http.ts#L1310)

## Functions

### accumulate

▸ **accumulate**\<`K`\>(`iterable`, `operator?`, `initial?`): `Generator`\<`number`, `void`, `void`\>

Make an iterator that returns accumulated sums, or accumulated results of other binary functions
(specified via the optional func argument).

Based on [Python's `itertools.accumulate`
function](https://docs.python.org/3/library/itertools.html#itertools.accumulate)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends `Iterable`\<`number`\> = `Iterable`\<`number`\> |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `iterable` | `K` | `undefined` | Iterable to accumulate values of |
| `operator` | `Operators` | `"+"` | Optional function that specifies the way items should be accumulated, or an arithmetic operator in string form to apply |
| `initial?` | `number` | `undefined` | Initial value to accumulate from, which is yielded once at the beginning if defined |

#### Returns

`Generator`\<`number`, `void`, `void`\>

- Generator of each item of `iterable`, each item accumulated from the previous values

**`Example`**

```ts
Array.from(accumulate([1, 2, 3, 4, 5])) // [1, 3, 6, 10, 15]
Array.from(accumulate([1, 2, 3, 4, 5], undefined, 100)) // [100, 101, 103, 106, 110, 115]
Array.from(accumulate([1, 2, 3, 4, 5], (prev, current) => prev * current)) // [1, 2, 6, 24, 120]
Array.from(accumulate([1, 2, 3, 4, 5], "*") // [1, 2, 6, 24, 120]
```

#### Defined in

[itertools.ts:128](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L128)

___

### arrayToChunks

▸ **arrayToChunks**\<`T`\>(`array`, `chunkSize?`): `T`[][]

Splits an array into chunks

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of items in the array |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `array` | `T`[] | `undefined` | Array to split |
| `chunkSize` | `number` | `3` | Size of array chunks |

#### Returns

`T`[][]

Array of each chunk in the form of arrays

**`Example`**

```ts
arrayToChunks([1, 2, 3, 4, 5, 5]) // [[1, 2, 3], [4, 5, 6]]
arrayToChunks([1, 2, 3, 4, 5, 5], 2) // [[1, 2], [3, 4], [5, 6]]
```

#### Defined in

[array.ts:30](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/array.ts#L30)

___

### baseGcd

▸ **baseGcd**(`first`, `second`): `number`

Recursive implementation of Euclid's GCD algorithm

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `first` | `number` | First number to get GCD for |
| `second` | `number` | Second number to get GCD for |

#### Returns

`number`

Gcd of first and second

**`Example`**

```ts
baseGcd(10, 100) // 10
baseGcd(128, 64) // 64
```

#### Defined in

[math.ts:21](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L21)

___

### between

▸ **between**(`lower`, `value`, `upper`): `number`

Keeps a number between an upper and lower bound

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `lower` | `number` | Lower bound (inclusive) |
| `value` | `number` | Value to bound |
| `upper` | `number` | Upper bound (inclusive) |

#### Returns

`number`

Bound number

**`Example`**

```ts
const num = 5

between(0, num, 10) // 5
between(-1, num, 3) // 3
between(10, num, 30) // 10
```

#### Defined in

[math.ts:207](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L207)

___

### capitalizeFirst

▸ **capitalizeFirst**(`str`): `string`

Capitalizes the first letter of a string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | String to apply capitalization to |

#### Returns

`string`

String with first letter capitalized

**`Example`**

```ts
capitalizeFirst("hello") // "Hello"
capitalizeFist("WORLD") // "WORLD"
capitalizeFirst("hello world!") // "Hello world!"
```

#### Defined in

[string.ts:21](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/string.ts#L21)

___

### ceil

▸ **ceil**(`num`, `precision?`): `number`

Ceils `num` to `n` decimal place

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | Number to ceil |
| `precision` | `number` | `0` | Decimal place to ceil to |

#### Returns

`number`

Ceiled number

**`Example`**

```ts
ceil(123.456, 2) // 123.46
ceil(123.456, 1) // 123.5
ceil(123.456, -2) // 100
```

#### Defined in

[math.ts:168](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L168)

___

### chain

▸ **chain**\<`T`, `K`\>(`...iterables`): `Generator`\<[`IterableValue`](../wiki/index#iterablevalue)\<[`IterableValue`](../wiki/index#iterablevalue)\<`K`\>\>, `void`, `void`\>

Chains `iterables` together into one iterable, from the first iterable until it is exhausted,
then proceeds to the next iterable, until all of the iterables are exhausted.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `K` | extends `Iterable`\<`T`\>[] = `Iterable`\<`T`\>[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...iterables` | `K` | Array of iterables to chain together |

#### Returns

`Generator`\<[`IterableValue`](../wiki/index#iterablevalue)\<[`IterableValue`](../wiki/index#iterablevalue)\<`K`\>\>, `void`, `void`\>

Generator of the chained iterables

**`Remarks`**

Used for treating consecutive sequences as a single sequence.

Based on [Python's `itertools.chain`
function](https://docs.python.org/3/library/itertools.html#itertools.chain)

**`Example`**

```ts
function* generator1(): Generator<string> {
    yield "a"
    yield "b"
}

function* generator2(): Generator<number> {
    yield 1
    yield 2
    yield 3
}

Array.from(chain(generator1(), generator2())) // ["a", "b", 1, 2, 3]
Array.from(chain(generator1(), generator2(), [4, 5, 6])) // ["a", "b", 1, 2, 3, 4, 5, 6]
```

#### Defined in

[itertools.ts:91](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L91)

___

### choice

▸ **choice**\<`T`\>(`arr`): `T`

Return a random element from the non-empty array `arr`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `arr` | `T`[] | Array to pick items from |

#### Returns

`T`

Random item chosen from arr

#### Defined in

[random.ts:36](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/random.ts#L36)

___

### compress

▸ **compress**\<`T`\>(`data`, `selectors`): `Generator`\<`T`, `void`, `void`\>

Make an iterator that filters elements from `data` returning only those that have a
corresponding element in `selectors` that is truthy. Stops when either the `data` or `selectors`
iterables has been exhausted.

Based on [Pythons `itertools.compress`
function](https://docs.python.org/3/library/itertools.html#itertools.compress)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Iterable`\<`T`\> | Iterable data to "compress" |
| `selectors` | `Iterable`\<`unknown`\> | Selectors which dictate if a value of `data` should be included |

#### Returns

`Generator`\<`T`, `void`, `void`\>

**`Example`**

```ts
Array.from(compress("abcdef", [1, 0, 1, 0, 1, 1])) // ["a", "c", "e", "f"]
Array.from(compress([1, 2, 3, 4, 5, 6], [true, false, true, false])) // [1, 3]
```

#### Defined in

[itertools.ts:379](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L379)

___

### count

▸ **count**\<`T`\>(`array`, `predicate`, `max?`): `number`

Counts items in array that match the predicate

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of value in the array |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `array` | `T`[] | Array to count items from |
| `predicate` | (`value`: `T`) => `unknown` | - |
| `max?` | `number` | Max number of items to count |

#### Returns

`number`

Number of counted items

**`Example`**

```ts
const array = [true, true, true, false, false, false, false]
count(array, (val) => val) // 3
count(array, (val) => !val) // 4
count(array, (val) => !val, 2) // 2
```

#### Defined in

[array.ts:58](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/array.ts#L58)

___

### createWrappedText

▸ **createWrappedText**(`text`, `lengthThreshold`, `hyphenThreshold?`, `delimiter?`): `string`[]

Splits text by maximum line length

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `text` | `string` | `undefined` | Text to split |
| `lengthThreshold` | `number` | `undefined` | Max line length, non-strict (string length will be up to and including the value of `threshold`) |
| `hyphenThreshold` | `number` | `defaultHyphenThreshold` | Percentage of line filled before a word should not be hyphenated. This allows long words to be hyphenated when neccesary, while shorter words will create a new line. A value of `0` will always prefer creating a new line instead of hyphenating, unless a word is longer than the set `threshold` (then it will be hyphenated as many times as needed). A value of `1` will always hyphenate words if they do not fit perfectly. A value between (1, +infty) will be interpreted as a length, rather than percentage. I should probably write a more detailed spec as to how this thing behaves. |
| `delimiter` | `string` \| `RegExp` | `" "` | String or Regex for splitting text |

#### Returns

`string`[]

Array of lines wrapped to threshold

#### Defined in

[string.ts:60](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/string.ts#L60)

___

### cycle

▸ **cycle**\<`T`, `K`\>(`iterable`): `Generator`\<[`IterableValue`](../wiki/index#iterablevalue)\<`K`\>, `void`, `void`\>

Make an iterator returning elements from the iterable and saving a copy of each. When the
iterable is exhausted, return elements from the saved copy. Repeats indefinitely.

Based on [Python's `itertools.cycle`
function](https://docs.python.org/3/library/itertools.html#itertools.cycle)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `K` | extends `Iterable`\<`T`\> = `Iterable`\<`T`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `K` | Iterable to cycle through |

#### Returns

`Generator`\<[`IterableValue`](../wiki/index#iterablevalue)\<`K`\>, `void`, `void`\>

Generator of the elements of `iterable`

**`Example`**

```ts
Array.from(zip([1, 2, 3], cycle("abc"))) // [[1, "a"], [2, "b"], [3, "c"]]
Array.from(cycle([1, 2, 3])) // [1, 2, 3, 1, 2, 3, 1, 2, 3 ...(forever)]
```

#### Defined in

[itertools.ts:219](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L219)

___

### debounce

▸ **debounce**\<`Args`\>(`func`, `ms`): (...`args`: `Args`) => `void`

Delay the execution of a function, and reset said delay if the function is called again within
the delay window.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Args` | extends `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | (...`args`: `Args`) => `void` | Function to debounce |
| `ms` | `number` | Time to wait |

#### Returns

`fn`

Debounced function

▸ (`...args`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `Args` |

##### Returns

`void`

**`Example`**

```ts
window.addEventListener(
    "resize",
    debounce((event) => console.log(event), 100),
)
```

#### Defined in

[functions.ts:51](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/functions.ts#L51)

___

### dropWhile

▸ **dropWhile**\<`T`\>(`iterable`, `predicate`): `Generator`\<`T`\>

Make an iterator that drops elements from `iterable` as long as the predicate is `true`;
afterwards, returns every element

Based on [Python's `itertools.dropwhile`
function](https://docs.python.org/3/library/itertools.html#itertools.dropwhile)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | Iterable to get and drop items from |
| `predicate` | (`val`: `T`) => `boolean` | Function that determines from which values to include |

#### Returns

`Generator`\<`T`\>

Generator of each item after the predicate is fulfulled

**`Remarks`**

The iterator does not produce _any_ output until the predicate first becomes false, so it may
have a lengthy start-up time.

**`Example`**

```ts
Array.from(dropWhile([1, 4, 6, 4, 1], (val) => val < 5)) // [6, 4, 1]
Array.from(dropWhile("abcdefg", (val) => val !== "d")) // ["d", "e", "f", "g"]
```

#### Defined in

[itertools.ts:411](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L411)

___

### enumerate

▸ **enumerate**\<`T`\>(`iterable`, `start?`): `Iterable`\<[index: number, value: T]\>

Array.entries equivalent with support for iterables

Based on [Python's enumerate](https://docs.python.org/3/library/functions.html#enumerate)

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | `undefined` | Iterable to enumerate |
| `start` | `number` | `0` | - |

#### Returns

`Iterable`\<[index: number, value: T]\>

Iterable with a tuple containing the index and value of the iterable item

**`Example`**

```ts
const seasons = ["Spring", "Summer", "Fall", "Winter"]

Array.from(enumerate(seasons)) // [[0, 'Spring'], [1, 'Summer'], [2, 'Fall'], [3, 'Winter']]
Array.from(enumerate(seasons, 1)) // [[1, 'Spring'], [2, 'Summer'], [3, 'Fall'], [4, 'Winter']]
```

#### Defined in

[itertools.ts:477](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L477)

___

### escapeRegex

▸ **escapeRegex**(`str`): `string`

Escapes string for use in regular expressions

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | String to escape regex characters |

#### Returns

`string`

String with values escaped for regex

**`Example`**

```ts
const string = "**string**"

new RegExp(string) // Uncaught SyntaxError: Invalid regular expression: /**string**​/: Nothing to repeat

new RegExp(escapeRegex(string)) // OK
```

#### Defined in

[regex.ts:25](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/regex.ts#L25)

___

### filter

▸ **filter**\<`T`\>(`iterable`, `predicate`, `maxSize?`): `Generator`\<`T`, `void`, `void`\>

Array.filter equivalent with size limit and support for iterables

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | `undefined` | Iterable to filter |
| `predicate` | (`value`: `T`, `index`: `number`) => `unknown` | `undefined` | Function to determine if item is filtered out or not |
| `maxSize` | `number` | `Infinity` | Max number of items in filter; stop after this number is reached |

#### Returns

`Generator`\<`T`, `void`, `void`\>

Generator of each item that isn't filtered and within the limit

**`Example`**

```ts
const array = [true, true, true, false, false, false, false]
Array.from(filter(array, (val) => val)) // [true, true, true]
Array.from(filter(array, (val) => val, 2)) // [true, true]
Array.from(filter("abcdefg", (val) => val !== "a", 3)) // ["b", "c", "d"]
```

#### Defined in

[itertools.ts:500](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L500)

___

### filterMap

▸ **filterMap**\<`T`, `K`\>(`array`, `callbackFn`): `K`[]

Map and filter in one loop

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of original values in the array |
| `K` | Typeof the new, filtered and mapped values |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `array` | `T`[] | Array to filter and map |
| `callbackFn` | `FilterMapCallback`\<`T`, `K`\> | Callback to call on every item, which should return an object that indicates whether or not the value should be shouldIncluded, and what the new value is |

#### Returns

`K`[]

Array of each item that goes through callbackFn

**`Example`**

```ts
const array = [true, true, true, false, false, false, false]

filterMap(array, (val, index) => ({
    shouldInclude: val,
    value: index,
})) // [0, 1, 2]

filterMap(array, (val, index) => ({
    shouldInclude: !val,
    value: index,
})) // [3, 4, 5, 6]
```

#### Defined in

[array.ts:112](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/array.ts#L112)

___

### floor

▸ **floor**(`num`, `precision?`): `number`

Floors `num` to `n` decimal place

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | Number to floor |
| `precision` | `number` | `0` | Decimal place to floor to |

#### Returns

`number`

Floored number

**`Example`**

```ts
floor(123.456, 2) // 123.45
floor(123.456, 1) // 123.4
floor(123.456, -2) // 100
```

#### Defined in

[math.ts:150](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L150)

___

### gcd

▸ **gcd**(`...numbers`): `number`

Computes the GCD using array reduce and Euclid's GCD algorithm

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...numbers` | [`number`, `number`, ...number[]] | All the numbers to get the GCD for - must include at least 2 numbers |

#### Returns

`number`

The gcd of all the numbers

**`Example`**

```ts
gcd(10, 20, 30) // 10
gcd(13924, 1249, 123, 3) // 1
```

#### Defined in

[math.ts:42](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L42)

___

### getPrimesUpTo

▸ **getPrimesUpTo**(`max`): `Generator`\<`number`\>

Generates all prime numbers up to `max` using the Sieve of Eratosthenes

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `max` | `number` | Prime number to go up to |

#### Returns

`Generator`\<`number`\>

Generator of each prime number

**`Example`**

```ts
Array.from(getPrimesUpTo(30)) // [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
Array.from(getPrimseUpTo(10)) // [2, 3, 5, 7]
Array.from(getPrimseUpTo(7)) // [2, 3, 5]
```

#### Defined in

[math.ts:85](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L85)

___

### increment

▸ **increment**(`start?`, `step?`): `Generator`\<`number`, `void`, `void`\>

Make an iterator that returns evenly spaced values `step` apart starting with number `start`

Based on [Python's `itertools.count`
function](https://docs.python.org/3/library/itertools.html#itertools.count)

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `start` | `number` | `0` | Start number |
| `step` | `number` | `1` | Amount to increment |

#### Returns

`Generator`\<`number`, `void`, `void`\>

Generator of evenly spaced values `step` apart starting with number `start`

**`Example`**

```ts
Array.from(zip([1, 2, 3], increment())) // [[1, 1], [2, 2], [3, 3]]
Array.from(increment()) // [0, 1, 2, 3, 4, ...(forever)]
Array.from(increment(10, 2)) // [10, 12, 14, 16, ...(forever)]
```

#### Defined in

[itertools.ts:255](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L255)

___

### inlineTry

▸ **inlineTry**\<`T`\>(`func`, `shouldKeepError`): `undefined` \| `T`

Tries to execute `func` and returns or discards any error that occurs

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of data that will be returned by the callback |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | () => `T` | Callback function |
| `shouldKeepError` | ``false`` | If error should be returned |

#### Returns

`undefined` \| `T`

Return value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

**`Example`**

```ts
inlineTry(() => {
    throw new Error("Error!")
}) // Error: Error!
inlineTry(() => {
    throw new Error("Error!")
}, false) // undefined
inlineTry(() => 1, true) // 1
inlineTry(() => 1, false) // 1
```

#### Defined in

[try.ts:69](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/try.ts#L69)

▸ **inlineTry**\<`T`\>(`func`, `shouldKeepError?`): `Error` \| `T`

Tries to execute `func` and returns or discards any error that occurs

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of data that will be returned by the callback |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | () => `T` | Callback function |
| `shouldKeepError?` | ``true`` | If error should be returned |

#### Returns

`Error` \| `T`

Return value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

**`Example`**

```ts
inlineTry(() => {
    throw new Error("Error!")
}) // Error: Error!
inlineTry(() => {
    throw new Error("Error!")
}, false) // undefined
inlineTry(() => 1, true) // 1
inlineTry(() => 1, false) // 1
```

#### Defined in

[try.ts:69](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/try.ts#L69)

___

### inlineTryPromise

▸ **inlineTryPromise**\<`T`\>(`func`, `shouldKeepError`): `Promise`\<`undefined` \| `T`\>

Tries to execute and await `func` and returns or discards any error that occurs

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of data that will be returned by the callback |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | () => `Promise`\<`T`\> | Callback function |
| `shouldKeepError` | ``false`` | If error should be returned |

#### Returns

`Promise`\<`undefined` \| `T`\>

Return value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

**`Example`**

```ts
await inlineTryPromise(async () => {
    await Promise.resolve()
    throw new Error("Error!")
}, true) // Error: Error!
await inlineTryPromise(async () => {
    await Promise.resolve()
    throw new Error("Error!")
}, false) // undefined
await inlineTryPromise(async () => await Promise.resolve(1), false) // 1
await inlineTryPromise(async () => await Promise.resolve(1), true) // 1
```

#### Defined in

[try.ts:150](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/try.ts#L150)

▸ **inlineTryPromise**\<`T`\>(`func`, `shouldKeepError?`): `Promise`\<`Error` \| `T`\>

Tries to execute and await `func` and returns or discards any error that occurs

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of data that will be returned by the callback |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | () => `Promise`\<`T`\> | Callback function |
| `shouldKeepError?` | ``true`` | If error should be returned |

#### Returns

`Promise`\<`Error` \| `T`\>

Return value of func. If an error is thrown, return it if `shouldKeepError` is true,
  else discard it

**`Example`**

```ts
await inlineTryPromise(async () => {
    await Promise.resolve()
    throw new Error("Error!")
}, true) // Error: Error!
await inlineTryPromise(async () => {
    await Promise.resolve()
    throw new Error("Error!")
}, false) // undefined
await inlineTryPromise(async () => await Promise.resolve(1), false) // 1
await inlineTryPromise(async () => await Promise.resolve(1), true) // 1
```

#### Defined in

[try.ts:150](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/try.ts#L150)

___

### isEqual

▸ **isEqual**(`val1`, `val2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if val1 and val2 are equal. Works like lodash isEqual, and is just as fast.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `val1` | `unknown` | Value to check for equality |
| `val2` | `unknown` | Value to compare against val1 |
| `maxDepth?` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two values are simply compared with `===`. If undefined, it will be treated as `Infinity`. It may be a good idea to set this value to prevent a catastrophe. |
| `maxLength?` | `number` | Max length of an array to crawl. If max length is reached, two arrays will simply be compared with `===`. If undefined, it will be treated as `Infinity`. It may be a good idea to set this value to prevent a catastrophe. |

#### Returns

`boolean`

If val1 is deeply equal to val2

**`Remarks`**

BEFORE YOU USE THIS: think to yourself, "Do I need this?" If there's another way, it's problably
faster. Deep equality checking is a very costly operation and should be used sparingly

#### Defined in

[deepEqual.ts:26](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/deepEqual.ts#L26)

___

### isEqualArray

▸ **isEqualArray**(`obj1`, `obj2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if arr1 and arr2 are equal, given that they are both arrays

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj1` | `unknown`[] | - |
| `obj2` | `unknown`[] | - |
| `maxDepth?` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two values are simply compared with `===`. If undefined, it will be treated as `Infinity`. It may be a good idea to set this value to prevent a catastrophe. |
| `maxLength?` | `number` | Max length of an array to crawl. If max length is reached, two arrays will simply be compared with `===`. If undefined, it will be treated as `Infinity`. It may be a good idea to set this value to prevent a catastrophe. |

#### Returns

`boolean`

If arr1 is deeply equal to arr2

#### Defined in

[deepEqual.ts:111](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/deepEqual.ts#L111)

___

### isEqualObject

▸ **isEqualObject**(`obj1`, `obj2`, `maxDepth?`, `maxLength?`): `boolean`

Checks if obj1 and obj2 are equal, given that they are both arrays

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj1` | `object` | Object to check for equality |
| `obj2` | `object` | Object to compare against val1 |
| `maxDepth?` | `number` | Max recursion depth to crawl an object. After max depth is reached, the two values are simply compared with `===`. If undefined, it will be treated as `Infinity`. It may be a good idea to set this value to prevent a catastrophe. |
| `maxLength?` | `number` | Max length of an array to crawl. If max length is reached, two arrays will simply be compared with `===`. If undefined, it will be treated as `Infinity`. It may be a good idea to set this value to prevent a catastrophe. |

#### Returns

`boolean`

If obj1 is deeply equal to obj2

#### Defined in

[deepEqual.ts:67](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/deepEqual.ts#L67)

___

### isErrorLike

▸ **isErrorLike**(`obj`): obj is Object

Check if error like (i.e has the name and message properties, both of which are strings)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `unknown` | Object to check |

#### Returns

obj is Object

If object is error-like

**`Example`**

```ts
isErrorLike(new Error()) // True
isErrorLike({name: "Error!", message: "This is an error", other: 0}) // True
isErrorLike({}) // False
isErrorLike({name: "Error", message: null}) // False

// Works as a typguard
const something = {name: "Error", message: "This is an error"} as unknown

if (isErrorLike(something)) {
    console.log(something.name) // No Typescript error
}
```

#### Defined in

[typeGuards.ts:60](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/typeGuards.ts#L60)

___

### isObject

▸ **isObject**(`obj`): obj is Object

Check if object like (`typeof object` and not null)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `unknown` | Object to check |

#### Returns

obj is Object

If object is error-like

**`Example`**

```ts
isErrorLike({}) // True
isErrorLike(/regex/) // True
isErrorLike(new Date()) // True
isErrorLike("string") // False

// Works as a typguard
const something = {} as unknown

if (isObject(something)) {
    // No Typescript error
    console.log(something.property)
}

if (typeof something === "object" && something !== null) {
    // Property 'property' does not exist on type 'object'. ts(2339)
    console.log(something.property)
}
```

#### Defined in

[typeGuards.ts:35](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/typeGuards.ts#L35)

___

### isPrime

▸ **isPrime**(`num`): `boolean`

Checks if a number is prime

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `num` | `number` | Number to check |

#### Returns

`boolean`

If `num` is prime or not

**`Example`**

```ts
isPrime(2) // true
isPrime(10) // false
isPrime(31) // true
```

#### Defined in

[math.ts:59](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L59)

___

### islice

▸ **islice**\<`T`\>(`iterable`): `Generator`\<`T`, `void`, `void`\>

Make an iterator that returns all the elements from `iterable` consecutively

Based on [Python's `itertools.islice`
function](https://docs.python.org/3/library/itertools.html#itertools.islice)

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | Iterable to get elements from |

#### Returns

`Generator`\<`T`, `void`, `void`\>

Generator of each element of iterable

**`Example`**

```ts
Array.from(islice("abcdefg")) // ["a", "b", "c", "d", "e", "f", "g"]
```

#### Defined in

[itertools.ts:622](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L622)

▸ **islice**\<`T`\>(`iterable`, `end`): `Generator`\<`T`, `void`, `void`\>

Make an iterator that returns the elements from `iterable` consecutively, from 0 - `end`

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | Iterable to get elements from |
| `end` | `number` | The index at which to stop slicing the iterable, non-inclusive |

#### Returns

`Generator`\<`T`, `void`, `void`\>

Generator of the elements from `iterable` sliced from 0 to `end`

**`Remarks`**

Sliced iterable is non-inclusive of `end`, where `end` is a non-negative number

Based on [Python's `itertools.islice`
function](https://docs.python.org/3/library/itertools.html#itertools.islice)

**`Example`**

```ts
Array.from(islice("abcdefg", 2)) // ["a", "b"]
```

#### Defined in

[itertools.ts:643](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L643)

▸ **islice**\<`T`\>(`iterable`, `start`, `end`): `Generator`\<`T`, `void`, `void`\>

Make an iterator that returns the elements from `iterable` consecutively, from `start` - `end`,

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | Iterable to get elements from |
| `start` | `number` | The index at which to start slicing the iterable |
| `end` | ``null`` \| `number` | The index at which to stop slicing the iterable, non-inclusive |

#### Returns

`Generator`\<`T`, `void`, `void`\>

Generator of the elements from `iterable` sliced from 0 to `end`

**`Remarks`**

Slice is non-inclusive of `end`, where `start` and `end` are non-negative numbers. If `end` is
null, slice from `start` to the end of the iterator

Based on [Python's `itertools.islice`
function](https://docs.python.org/3/library/itertools.html#itertools.islice)

**`Example`**

```ts
Array.from(islice("abcdefg", 2, 4)) // ["c", "d"]
Array.from(islice("abcdefg", 2, null)) // ["c", "d", "e", "f", "g"]
```

#### Defined in

[itertools.ts:667](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L667)

▸ **islice**\<`T`\>(`iterable`, `start`, `end`, `step`): `Generator`\<`T`, `void`, `void`\>

Make an iterator that returns the elements from `iterable` for every `step`th element, from
`start` - `end`

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | Iterable to get elements from |
| `start` | `number` | The index at which to start slicing the iterable |
| `end` | ``null`` \| `number` | The index at which to stop slicing the iterable, non-inclusive |
| `step` | `number` | The increment at which to slice items |

#### Returns

`Generator`\<`T`, `void`, `void`\>

Generator of the elements from `iterable` sliced from 0 to `end`

**`Remarks`**

Slice is non-inclusive of `end`, where `start`, `end`, and `step` are non-negative numbers. If
`end` is null, slice from `start` to the end of the iterator

Based on [Python's `itertools.islice`
function](https://docs.python.org/3/library/itertools.html#itertools.islice)

**`Example`**

```ts
Array.from(islice("abcdefg", 0, null, 2)) // ["a", "c", "e", "g"]
Array.from(islice("abcdefg", 0, 4, 2)) // ["a", "c"]
```

#### Defined in

[itertools.ts:697](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L697)

___

### map

▸ **map**\<`T`, `K`\>(`iterable`, `transformer`): `Generator`\<`K`, `void`, `void`\>

Array.map equivalent with support for iterables

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |
| `K` | Type of the transformer function's return |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | Iterable with items to map |
| `transformer` | (`val`: `T`, `index`: `number`) => `K` | Function to transform each item in iterable |

#### Returns

`Generator`\<`K`, `void`, `void`\>

Generator of each item, passed through the `transformer` function

**`Example`**

```ts
const array = [1, 2, 3, 4, 5, 6]
Array.from(map(array, (val) => val % 2 === 0)) // [false, true, false, true, false, true]
Array.from(map(array, (val) => val - 1)) // [0, 1, 2, 3, 4, 5]
Array.from(map("abc", (val: string) => val + "a")) // ["aa", "ba", "ca"]
```

#### Defined in

[itertools.ts:541](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L541)

___

### objectEntries

▸ **objectEntries**\<`T`\>(`obj`): `Generator`\<\{ [K in keyof T]: [K, T[K]] }[keyof `T`], `void`, `void`\>

Better `Object.entries`, which is faster, returns an iterator instead of an array (more memory
efficient), and is typed better

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Object` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `T` | Object to get entries for |

#### Returns

`Generator`\<\{ [K in keyof T]: [K, T[K]] }[keyof `T`], `void`, `void`\>

Generator producing the key and value of each item

**`Example`**

```ts
Array.from(objectEntries({a: 1, b: 2})) // [["a", 1], ["b", 2]]
```

#### Defined in

[object.ts:20](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/object.ts#L20)

___

### omit

▸ **omit**\<`T`, `K`\>(`obj`, `...keys`): `Omit`\<`T`, `K`[`number`]\>

Omits values from an object and creates a new object

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Object` | Type of the object to omit items from |
| `K` | extends keyof `T`[] | Type of the keys used to omit items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `T` | Object to omit keys from |
| `...keys` | `K` | Keys to omit |

#### Returns

`Omit`\<`T`, `K`[`number`]\>

Object from omitted values

**`Example`**

```ts
omit({a: 1, b: 2, c: 3}, "a", "b") // {c: 3}
```

#### Defined in

[object.ts:109](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/object.ts#L109)

___

### pick

▸ **pick**\<`T`, `K`\>(`obj`, `...keys`): `Pick`\<`T`, `K`[`number`]\>

Picks values from an object and creates a new object

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Object` | Type of the object to pick items from |
| `K` | extends keyof `T`[] | Type of the keys used to pick out items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `T` | Object to pick keys from |
| `...keys` | `K` | Keys to pick |

#### Returns

`Pick`\<`T`, `K`[`number`]\>

Object from picked values

**`Example`**

```ts
pick({a: 1, b: 2, c: 3}, "a", "b") // {a: 1, b: 2}
```

#### Defined in

[object.ts:51](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/object.ts#L51)

___

### pickAll

▸ **pickAll**\<`T`, `K`\>(`obj`, `...keys`): `Pick`\<`T`, `K`[`number`]\>

Picks values from an object and creates a new object, and picks undefined properties as well

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Object` | Type of the object to pick items from |
| `K` | extends keyof `T`[] | Type of the keys used to pick out items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `T` | Object to pick keys from |
| `...keys` | `K` | Keys to pick |

#### Returns

`Pick`\<`T`, `K`[`number`]\>

Object from picked values

**`Example`**

```ts
pick({a: 1, b: 2, c: 3}, "a", "b") // {a: 1, b: 2, d: undefined}
```

#### Defined in

[object.ts:81](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/object.ts#L81)

___

### randint

▸ **randint**(`min`, `max`): `number`

Generates a pseudo-random integer N, such that `min <= N < max`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | `number` | Smallest random integer possible |
| `max` | `number` | Largest random integer possible, non-inclusive |

#### Returns

`number`

Random integer between `min` and `max`

#### Defined in

[random.ts:14](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/random.ts#L14)

___

### range

▸ **range**(`stop`): `Generator`\<`number`, `void`, `void`\>

Make an iterator that generates numbers by increments by `1` from `[0, stop)`

Based on [Python's `range` class](https://docs.python.org/3/library/stdtypes.html#range)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `stop` | `number` | End of range |

#### Returns

`Generator`\<`number`, `void`, `void`\>

Generator of evenly spaced values from `0` (inclusive) to `stop` (non-inclusive) by
  increments of 1

**`Example`**

```ts
Array.from(range(10)) // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
Array.from(range(1, 11)) // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Array.from(range(0, 30, 5)) // [0, 5, 10, 15, 20, 25]
Array.from(range(0, 10, 3)) // [0, 3, 6, 9]
Array.from(range(0, -10, -1)) // [0, -1, -2, -3, -4, -5, -6, -7, -8, -9]
Array.from(range(0)) // []
Array.from(range(1, 0)) // []
```

#### Defined in

[itertools.ts:288](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L288)

▸ **range**(`start`, `stop`, `step?`): `Generator`\<`number`, `void`, `void`\>

Make an iterator that generates numbers by increments by `step` from `[start, stop)`

Based on [Python's `range` class](https://docs.python.org/3/library/stdtypes.html#range)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start` | `number` | Start of range |
| `stop` | `number` | End of range |
| `step?` | `number` | Increment step, `1` by default |

#### Returns

`Generator`\<`number`, `void`, `void`\>

Generator of evenly spaced values from `0` (inclusive) to `end` (non-inclusive) by
  increments of 1

**`Example`**

```ts
Array.from(range(10)) // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
Array.from(range(1, 11)) // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Array.from(range(0, 30, 5)) // [0, 5, 10, 15, 20, 25]
Array.from(range(0, 10, 3)) // [0, 3, 6, 9]
Array.from(range(0, -10, -1)) // [0, -1, -2, -3, -4, -5, -6, -7, -8, -9]
Array.from(range(0)) // []
Array.from(range(1, 0)) // []
```

#### Defined in

[itertools.ts:313](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L313)

___

### reduce

▸ **reduce**\<`T`\>(`iterable`, `reducer`, `defaultValue?`): `T`

Array.reduce equivalent with support for iterables

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the iterable's items |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | Iterable with items to map |
| `reducer` | (`accumulated`: `T`, `currentValue`: `T`, `index`: `number`) => `T` | - |
| `defaultValue?` | `T` | - |

#### Returns

`T`

Generator of each item, passed through the `transformer` function

**`Example`**

```ts
const array = [1, 2, 3, 4, 5, 6]
reduce([], (val: number) => val + 1) // Uncaught TypeError: Reduce of empty array with no initial value
reduce(array, (prev, current) => prev + current) // 15
reduce(array, (prev, current) => prev + current, 10) // 25
reduce("abcdef", (prev, current) => (current === "c" ? prev : prev + current)) // "abdef"
```

**`Throws`**

TypeError - if an empty array is given with no initial value

#### Defined in

[itertools.ts:574](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L574)

___

### repeat

▸ **repeat**\<`T`\>(`item`, `times?`): `Generator`\<`T`, `void`, `void`\>

Make an iterator that yields `item` over and over again. Runs indefinitely unless the `times`
argument is specified.

Based on [Pythons `itertools.repeat`
function](https://docs.python.org/3/library/itertools.html#itertools.repeat)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | `T` | Item to repeat |
| `times?` | `number` | Number of times to repeat `item`, or `undefined` for indefinite repeat |

#### Returns

`Generator`\<`T`, `void`, `void`\>

Generator of `item` until `times` is reached

**`Example`**

```ts
Array.from(repeat(10, 3)) // [10, 10, 10]
Array.from(zip([1, 2, 3], repeat(10))) // [[1, 10], [2, 10], [3, 10]]
```

#### Defined in

[itertools.ts:190](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L190)

___

### round

▸ **round**(`num`, `precision?`): `number`

Round `num` to `n` decimal place

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | Number to round |
| `precision` | `number` | `0` | Decimal place to round to |

#### Returns

`number`

Rounded number

**`Example`**

```ts
round(123.456, 2) // 123.46
round(123.456, 1) // 123.5
round(123.456, -2) // 100
```

#### Defined in

[math.ts:132](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L132)

___

### runIfDefined

▸ **runIfDefined**\<`T`, `R`\>(`value`, `func`): `undefined` \| `R`

Passes `value` into `func` if defined, otherwise skips it

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Parameter type |
| `R` | Function return type |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `undefined` \| `T` | Value to pass into function |
| `func` | (`param`: `T`) => `R` | Function to call if value is defined |

#### Returns

`undefined` \| `R`

Undefined if `value` is undefined, else function result

**`Deprecated`**

Use optional chaining instead

**`Example`**

```ts
let myValue: string | undefined = undefined

runIfDefined(myValue, myFunc) // No-op
// Same as
// myValue === undefined ? undefined : myFunc(myValue)

myValue = "string"

runIfDefined(myValue, myFunc) // Runs myFunc with myValue
```

#### Defined in

[functions.ts:31](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/functions.ts#L31)

___

### shuffle

▸ **shuffle**\<`T`\>(`array`, `cycles?`): `T`[]

Shuffles an array in-place and returns the array

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `array` | `T`[] | `undefined` | Array to shuffle |
| `cycles` | `number` | `1` | Number of shuffle cycles to go through |

#### Returns

`T`[]

Reference to array

#### Defined in

[array.ts:136](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/array.ts#L136)

___

### takeWhile

▸ **takeWhile**\<`T`\>(`iterable`, `predicate`): `Generator`\<`T`\>

Make an iterator that returns elements from `iterable` as long as the predicate is `true`, and
stops after it returns `false`

Based on [Python's `itertools.takewhile`
function](https://docs.python.org/3/library/itertools.html#itertools.takewhile)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`\<`T`\> | Iterable to get and take items from |
| `predicate` | (`val`: `T`) => `boolean` | Function that determines from which values to include |

#### Returns

`Generator`\<`T`\>

Generator of each item until `predicate` returns `false`

**`Example`**

```ts
Array.from(takeWhile([1, 4, 6, 4, 1], (val) => val < 5)) // [1, 4]
Array.from(takeWhile("abcdefg", (val) => val !== "d")) // ["a", "b", "c"]
```

#### Defined in

[itertools.ts:446](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L446)

___

### toTitleCase

▸ **toTitleCase**(`str`): `string`

Converts a string to title case, i.e the first letter of each "word" is capitalized, and the
rest converted to lowercase

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | String to apply capitalizations to |

#### Returns

`string`

String in title case

**`Example`**

```ts
toTitleCase("hello world!") // "Hello World"
toTitleCase("This is a Title") // "This Is A Title"
```

#### Defined in

[string.ts:38](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/string.ts#L38)

___

### trunc

▸ **trunc**(`num`, `precision?`): `number`

Truncate `num` to `n` decimal place

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | Number to truncate |
| `precision` | `number` | `0` | Decimal place to truncate to |

#### Returns

`number`

Truncated number

**`Example`**

```ts
trunc(123.456, 2) // 123.46
trunc(123.456, 1) // 123.5
trunc(123.456, -2) // 100
```

#### Defined in

[math.ts:186](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/math.ts#L186)

___

### uniform

▸ **uniform**(`min`, `max`): `number`

Generates a pseudo-random floating point number N, such that `min <= N < max`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | `number` | Smallest random integer possible |
| `max` | `number` | Largest random integer possible, non-inclusive |

#### Returns

`number`

Random floating point number between `min` and `max`

#### Defined in

[random.ts:28](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/random.ts#L28)

___

### zip

▸ **zip**\<`T`\>(`...iterables`): `Generator`\<`GetIteratorTupleValues`\<`T`\>, `void`, `void`\>

Creates a generator of the n'th element of _each_ iterable, such that `n < length of smallest
iterable`

Based on [Python's `zip` function](https://docs.python.org/3/library/functions.html#zip)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Iterable`\<`unknown`\>[] = `Iterable`\<`unknown`\>[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...iterables` | `T` | Array of iterables to zip together |

#### Returns

`Generator`\<`GetIteratorTupleValues`\<`T`\>, `void`, `void`\>

Generator of the n'th element of each iterable, such that `n < length of smallest
  iterable`

**`Example`**

```ts
function* generator1(): Generator<string> {
    yield "a"
    yield "b"
}

function* generator2(): Generator<number> {
    yield 1
    yield 2
    yield 3
}

Array.from(zip(generator1(), generator2())) // [["a", 1], ["b", 2]]
Array.from(zip(["a", "b"], [1, 2, 3])) // [["a", 1], ["b", 2]]
```

#### Defined in

[itertools.ts:45](https://github.com/Luke-zhang-04/utils/blob/2d54ffb0f7d85781cecb12841b0b079b006a4b58/src/itertools.ts#L45)
