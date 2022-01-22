# Enumeration: Status

[index](../wiki/index).[default](../wiki/index.default).Status

## Hypertext Transfer Protocol (HTTP) response status codes

HTTP response status codes indicate whether a specific HTTP request has been successfully
completed. Responses are grouped in five classes:

1. Informational responses (100–199)
2. Successful responses (200–299)
3. Redirects (300–399)
4. Client errors (400–499)
5. Server errors (500–599)

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

## Table of contents

### Enumeration members

- [Accepted](../wiki/index.default.Status#accepted)
- [AlreadyReported](../wiki/index.default.Status#alreadyreported)
- [BadGateway](../wiki/index.default.Status#badgateway)
- [BadRequest](../wiki/index.default.Status#badrequest)
- [Conflict](../wiki/index.default.Status#conflict)
- [Continue](../wiki/index.default.Status#continue)
- [Created](../wiki/index.default.Status#created)
- [EarlyHints](../wiki/index.default.Status#earlyhints)
- [ExpectationFailed](../wiki/index.default.Status#expectationfailed)
- [FailedDependency](../wiki/index.default.Status#faileddependency)
- [Forbidden](../wiki/index.default.Status#forbidden)
- [Found](../wiki/index.default.Status#found)
- [GatewayTimeout](../wiki/index.default.Status#gatewaytimeout)
- [Gone](../wiki/index.default.Status#gone)
- [HTTPVersionNotSupported](../wiki/index.default.Status#httpversionnotsupported)
- [IMUsed](../wiki/index.default.Status#imused)
- [ImATeapot](../wiki/index.default.Status#imateapot)
- [InsufficientStorage](../wiki/index.default.Status#insufficientstorage)
- [InternalError](../wiki/index.default.Status#internalerror)
- [InternalServerError](../wiki/index.default.Status#internalservererror)
- [LengthRequired](../wiki/index.default.Status#lengthrequired)
- [Locked](../wiki/index.default.Status#locked)
- [LoopDetected](../wiki/index.default.Status#loopdetected)
- [MethodNotAllowed](../wiki/index.default.Status#methodnotallowed)
- [MisdirectedRequest](../wiki/index.default.Status#misdirectedrequest)
- [MovedPermanently](../wiki/index.default.Status#movedpermanently)
- [MultiStatus](../wiki/index.default.Status#multistatus)
- [MultipleChoices](../wiki/index.default.Status#multiplechoices)
- [NetworkAuthenticationRequired](../wiki/index.default.Status#networkauthenticationrequired)
- [NoContent](../wiki/index.default.Status#nocontent)
- [NonAuthoritativeInformation](../wiki/index.default.Status#nonauthoritativeinformation)
- [NotAcceptable](../wiki/index.default.Status#notacceptable)
- [NotExtended](../wiki/index.default.Status#notextended)
- [NotFound](../wiki/index.default.Status#notfound)
- [NotImplemented](../wiki/index.default.Status#notimplemented)
- [NotModified](../wiki/index.default.Status#notmodified)
- [Ok](../wiki/index.default.Status#ok)
- [PartialContent](../wiki/index.default.Status#partialcontent)
- [PayloadTooLarge](../wiki/index.default.Status#payloadtoolarge)
- [PaymentRequired](../wiki/index.default.Status#paymentrequired)
- [PermanentRedirect](../wiki/index.default.Status#permanentredirect)
- [PreconditionFailed](../wiki/index.default.Status#preconditionfailed)
- [PreconditionRequired](../wiki/index.default.Status#preconditionrequired)
- [Processing](../wiki/index.default.Status#processing)
- [ProxyAuthenticationRequired](../wiki/index.default.Status#proxyauthenticationrequired)
- [RangeNotSatisfiable](../wiki/index.default.Status#rangenotsatisfiable)
- [RequestHeaderFieldsTooLarge](../wiki/index.default.Status#requestheaderfieldstoolarge)
- [RequestTimeout](../wiki/index.default.Status#requesttimeout)
- [ResetContent](../wiki/index.default.Status#resetcontent)
- [SeeOther](../wiki/index.default.Status#seeother)
- [ServiceUnavailable](../wiki/index.default.Status#serviceunavailable)
- [SwitchProxy](../wiki/index.default.Status#switchproxy)
- [SwitchingProtocols](../wiki/index.default.Status#switchingprotocols)
- [TemporaryRedirect](../wiki/index.default.Status#temporaryredirect)
- [TooManyRequests](../wiki/index.default.Status#toomanyrequests)
- [URITooLong](../wiki/index.default.Status#uritoolong)
- [Unauthorized](../wiki/index.default.Status#unauthorized)
- [UnavailableForLegalReasons](../wiki/index.default.Status#unavailableforlegalreasons)
- [UnprocessableEntity](../wiki/index.default.Status#unprocessableentity)
- [UnsupportedMediaType](../wiki/index.default.Status#unsupportedmediatype)
- [UpgradeRequired](../wiki/index.default.Status#upgraderequired)
- [UseProxy](../wiki/index.default.Status#useproxy)
- [VariantAlsoNegotiates](../wiki/index.default.Status#variantalsonegotiates)

## Enumeration members

### Accepted

• **Accepted** = `202`

## 202 Accepted

The HyperText Transfer Protocol (HTTP) **`202 Accepted`** response status code indicates
that the request has been accepted for processing, but the processing has not been
completed; in fact, processing may not have started yet. The request might or might not
eventually be acted upon, as it might be disallowed when processing actually takes place.

202 is non-committal, meaning that there is no way for the HTTP to later send an
asynchronous response indicating the outcome of processing the request. It is intended for
cases where another process or server handles the request, or for batch processing.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202)

#### Defined in

[http.ts:138](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L138)

___

### AlreadyReported

• **AlreadyReported** = `208`

## Already Reported

**[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)**

The members of a DAV binding have already been enumerated in a preceding part of the
(multistatus) response, and are not being included again.

#### Defined in

[http.ts:224](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L224)

___

### BadGateway

• **BadGateway** = `502`

## 502 Bad Gateway

The HyperText Transfer Protocol (HTTP) **`502 Bad Gateway`** server error response code
indicates that the server, while acting as a gateway or proxy, received an invalid response
from the upstream server.

**Note:** A [Gateway](https://en.wikipedia.org/wiki/Gateway_(telecommunications)) might
refer to different things in networking and a 502 error is usually not something you can
fix, but requires a fix by the web server or the proxies you are trying to get access through.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/502](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/502)

#### Defined in

[http.ts:896](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L896)

___

### BadRequest

• **BadRequest** = `400`

## 400 Bad Request

The HyperText Transfer Protocol (HTTP) **`400 Bad Request`** response status code indicates
that the server cannot or will not process the request due to something that is perceived to
be a client error (for example, malformed request syntax, invalid request message framing,
or deceptive request routing).

**Warning:** The client should not repeat this request without modification.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400)

#### Defined in

[http.ts:422](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L422)

___

### Conflict

• **Conflict** = `409`

## 409 Conflict

The HTTP **`409 Conflict`** response status code indicates a request conflict with current
state of the target resource.

Conflicts are most likely to occur in response to a
[`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) request. For example, you may get a 409 response
when uploading a file which is older than the one already on the server resulting in a
version control conflict.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409)

#### Defined in

[http.ts:579](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L579)

___

### Continue

• **Continue** = `100`

## 100 Continue

The HTTP **`100 Continue`** informational status response code indicates that everything so
far is OK and that the client should continue with the request or ignore it if it is already
finished.

To have a server check the request's headers, a client must send
[`Expect`](/en-US/docs/Web/HTTP/Headers/Expect)`: 100-continue` as a header in its initial
request and receive a `100 Continue` status code in response before sending the body.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100)

#### Defined in

[http.ts:48](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L48)

___

### Created

• **Created** = `201`

## 201 Created

The HTTP **`201 Created`** success status response code indicates that the request has
succeeded and has led to the creation of a resource. The new resource is effectively created
before this response is sent back and the new resource is returned in the body of the
message, its location being either the URL of the request, or the content of the
[`Location`](/en-US/docs/Web/HTTP/Headers/Location) header.

The common use case of this status code is as the result of a
[`POST`](/en-US/docs/Web/HTTP/Methods/POST) request.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201)

#### Defined in

[http.ts:122](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L122)

___

### EarlyHints

• **EarlyHints** = `103`

## 103 Early Hints

The HTTP **`103 Early Hints`** information response status code is primarily intended to be
used with the [`Link`](/en-US/docs/Web/HTTP/Headers/Link) header to allow the user agent to
start preloading resources while the server is still preparing a response.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103)

#### Defined in

[http.ts:89](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L89)

___

### ExpectationFailed

• **ExpectationFailed** = `417`

## 417 Expectation Failed

The HTTP **`417 Expectation Failed`** client error response code indicates that the
expectation given in the request's [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect) header
could not be met.

See the [`Expect`](/en-US/docs/Web/HTTP/Headers/Expect) header for more details.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/417](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/417)

#### Defined in

[http.ts:699](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L699)

___

### FailedDependency

• **FailedDependency** = `424`

## Failed Dependency

**[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)**

The request failed due to failure of a previous request.

#### Defined in

[http.ts:753](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L753)

___

### Forbidden

• **Forbidden** = `403`

## 403 Forbidden

The HTTP **`403 Forbidden`** response status code indicates that the server understands the
request but refuses to authorize it.

This status is similar to [`401`](/en-US/docs/Web/HTTP/Status/401), but for the **`403
Forbidden`** status code re-authenticating makes no difference. The access is permanently
forbidden and tied to the application logic, such as insufficient rights to a resource.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403)

#### Defined in

[http.ts:476](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L476)

___

### Found

• **Found** = `302`

## 302 Found

The HyperText Transfer Protocol (HTTP) **`302 Found`** redirect status response code
indicates that the resource requested has been temporarily moved to the URL given by the
[`Location`](/en-US/docs/Web/HTTP/Headers/Location) header. A browser redirects to this page
but search engines don't update their links to the resource (in 'SEO-speak', it is said that
the 'link-juice' is not sent to the new URL).

Even if the specification requires the method (and the body) not to be altered when the
redirection is performed, not all user-agents conform here - you can still find this type of
bugged software out there. It is therefore recommended to set the `302` code only as a
response for [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or
[`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) methods and to use [`307 Temporary
Redirect`](/en-US/docs/Web/HTTP/Status/307) instead, as the method change is explicitly
prohibited in that case.

In the cases where you want the method used to be changed to
[`GET`](/en-US/docs/Web/HTTP/Methods/GET), use [`303 See
Other`](/en-US/docs/Web/HTTP/Status/303) instead. This is useful when you want to give a
response to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) method that is not the uploaded
resource but a confirmation message such as: 'you successfully uploaded XYZ'.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302)

#### Defined in

[http.ts:297](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L297)

___

### GatewayTimeout

• **GatewayTimeout** = `504`

## 504 Gateway Timeout

The HyperText Transfer Protocol (HTTP) **`504 Gateway Timeout`** server error response code
indicates that the server, while acting as a gateway or proxy, did not get a response in
time from the upstream server that it needed in order to complete the request.

**Note:** A [Gateway](https://en.wikipedia.org/wiki/Gateway_(telecommunications)) might
refer to different things in networking and a 504 error is usually not something you can
fix, but requires a fix by the web server or the proxies you are trying to get access through.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504)

#### Defined in

[http.ts:931](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L931)

___

### Gone

• **Gone** = `410`

## 410 Gone

The HyperText Transfer Protocol (HTTP) **`410 Gone`** client error response code indicates
that access to the target resource is no longer available at the origin server and that this
condition is likely to be permanent.

If you don't know whether this condition is temporary or permanent, a
[`404`](/en-US/docs/Web/HTTP/Status/404) status code should be used instead.

**Note:** A 410 response is cacheable by default.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410)

#### Defined in

[http.ts:595](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L595)

___

### HTTPVersionNotSupported

• **HTTPVersionNotSupported** = `505`

## 505 HTTP Version Not Supported

The HyperText Transfer Protocol (HTTP) **`505 HTTP Version Not Supported`** response status
code indicates that the HTTP version used in the request is not supported by the server.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/505](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/505)

#### Defined in

[http.ts:941](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L941)

___

### IMUsed

• **IMUsed** = `226`

## IM Used

**[HTTP Delta encoding](https://datatracker.ietf.org/doc/html/rfc3229)**

The server has fulfilled a `GET` request for the resource, and the response is a
representation of the result of one or more instance-manipulations applied to the current instance.

#### Defined in

[http.ts:234](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L234)

___

### ImATeapot

• **ImATeapot** = `418`

## 418 I'm a teapot

The HTTP **`418 I'm a teapot`** client error response code indicates that the server refuses
to brew coffee because it is, permanently, a teapot. A combined coffee/tea pot that is
temporarily out of coffee should instead return 503. This error is a reference to Hyper Text
Coffee Pot Control Protocol defined in April Fools' jokes in 1998 and 2014.

Some websites use this response for requests they do not wish to handle, such as automated queries.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418)

#### Defined in

[http.ts:713](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L713)

___

### InsufficientStorage

• **InsufficientStorage** = `507`

## 507 Insufficient Storage

The HyperText Transfer Protocol (HTTP) **`507 Insufficient Storage`** response status code
may be given in the context of the Web Distributed Authoring and Versioning (WebDAV)
protocol (see [RFC 4918](https://datatracker.ietf.org/doc/html/rfc4918)).

It indicates that a method could not be performed because the server cannot store the
representation needed to successfully complete the request.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/507](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/507)

#### Defined in

[http.ts:971](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L971)

___

### InternalError

• **InternalError** = `500`

## 500 Internal Server Error

The HyperText Transfer Protocol (HTTP) **`500 Internal Server Error`** server error response
code indicates that the server encountered an unexpected condition that prevented it from
fulfilling the request.

This error response is a generic "catch-all" response. Usually, this indicates the server
cannot find a better 5xx error code to response. Sometimes, server administrators log error
responses like the 500 status code with more details about the request to prevent the error
from happening again in the future.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500)

#### Defined in

[http.ts:842](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L842)

___

### InternalServerError

• **InternalServerError** = `500`

## 500 Internal Server Error

The HyperText Transfer Protocol (HTTP) **`500 Internal Server Error`** server error response
code indicates that the server encountered an unexpected condition that prevented it from
fulfilling the request.

This error response is a generic "catch-all" response. Usually, this indicates the server
cannot find a better 5xx error code to response. Sometimes, server administrators log error
responses like the 500 status code with more details about the request to prevent the error
from happening again in the future.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500)

#### Defined in

[http.ts:858](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L858)

___

### LengthRequired

• **LengthRequired** = `411`

## 411 Length Required

The HyperText Transfer Protocol (HTTP) **`411 Length Required`** client error response code
indicates that the server refuses to accept the request without a defined
[`Content-Length`](/en-US/docs/Web/HTTP/Headers/Content-Length) header.

**Note:** by specification, when sending data in a series of chunks, the `Content-Length`
header is omitted and at the beginning of each chunk you need to add the length of the
current chunk in hexadecimal format. See
[`Transfer-Encoding`](/en-US/docs/Web/HTTP/Headers/Transfer-Encoding) for more details.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/411](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/411)

#### Defined in

[http.ts:611](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L611)

___

### Locked

• **Locked** = `423`

## Locked

**[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)**

The resource that is being accessed is locked.

#### Defined in

[http.ts:744](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L744)

___

### LoopDetected

• **LoopDetected** = `508`

## 508 Loop Detected

The HyperText Transfer Protocol (HTTP) **`508 Loop Detected`** response status code may be
given in the context of the Web Distributed Authoring and Versioning (WebDAV) protocol.

It indicates that the server terminated an operation because it encountered an infinite loop
while processing a request with "Depth: infinity". This status indicates that the entire
operation failed.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/508](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/508)

#### Defined in

[http.ts:985](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L985)

___

### MethodNotAllowed

• **MethodNotAllowed** = `405`

## 405 Method Not Allowed

The HyperText Transfer Protocol (HTTP) **`405 Method Not Allowed`** response status code
indicates that the server knows the request method, but the target resource doesn't support
this method.

The server **must** generate an **`Allow`** header field in a 405 status code response. The
field must contain a list of methods that the target resource currently supports.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405)

#### Defined in

[http.ts:505](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L505)

___

### MisdirectedRequest

• **MisdirectedRequest** = `421`

## Misdirected Request

The request was directed at a server that is not able to produce a response. This can be
sent by a server that is not configured to produce responses for the combination of scheme
and authority that are included in the request URI.

#### Defined in

[http.ts:722](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L722)

___

### MovedPermanently

• **MovedPermanently** = `301`

## 301 Moved Permanently

The HyperText Transfer Protocol (HTTP) **`301 Moved Permanently`** redirect status response
code indicates that the resource requested has been definitively moved to the URL given by
the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. A browser redirects to this
page and search engines update their links to the resource (in 'SEO-speak', it is said that
the 'link-juice' is sent to the new URL).

Even if the specification requires the method (and the body) not to be altered when the
redirection is performed, not all user-agents align with it - you can still find this type
of bugged software out there. It is therefore recommended to use the `301` code only as a
response for [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or
[`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) methods and to use the [`308 Permanent
Redirect`](/en-US/docs/Web/HTTP/Status/308) for [`POST`](/en-US/docs/Web/HTTP/Methods/POST)
methods instead, as the method change is explicitly prohibited with this status.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301)

#### Defined in

[http.ts:270](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L270)

___

### MultiStatus

• **MultiStatus** = `207`

## Multi-Status

**[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)**

The message body that follows is an XML message and can contain a number of separate
response codes, depending on how many sub-requests were made.

#### Defined in

[http.ts:214](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L214)

___

### MultipleChoices

• **MultipleChoices** = `300`

## 300 Multiple Choices

The HTTP **`300 Multiple Choices`** redirect status response code indicates that the request
has more than one possible responses. The user-agent or the user should choose one of them.
As there is no standardized way of choosing one of the responses, this response code is very
rarely used.

If the server has a preferred choice, it should generate a
[`Location`](/en-US/docs/Web/HTTP/Headers/Location) header.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/300](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/300)

#### Defined in

[http.ts:249](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L249)

___

### NetworkAuthenticationRequired

• **NetworkAuthenticationRequired** = `511`

## 511 Network Authentication Required

The HTTP **`511 Network Authentication Required`** response status code indicates that the
client needs to authenticate to gain network access.

This status is not generated by origin servers, but by intercepting proxies that control
access to the network.

Network operators sometimes require some authentication, acceptance of terms, or other user
interaction before granting access (for example in an internet café or at an airport). They
often identify clients who have not done so using their Media Access Control (MAC) addresses.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/511](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/511)

#### Defined in

[http.ts:1018](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L1018)

___

### NoContent

• **NoContent** = `204`

## 204 No Content

The HTTP **`204 No Content`** success status response code indicates that a request has
succeeded, but that the client doesn't need to navigate away from its current page.

This might be used, for example, when implementing "save and continue editing" functionality
for a wiki site. In this case a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) request would be
used to save the page, and the `204 No Content` response would be sent to indicate that the
editor should not be replaced by some other page.

A 204 response is cacheable by default (an [`ETag`](/en-US/docs/Web/HTTP/Headers/ETag)
header is included in such a response).

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204)

#### Defined in

[http.ts:173](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L173)

___

### NonAuthoritativeInformation

• **NonAuthoritativeInformation** = `203`

## 203 Non-Authoritative Information

The HTTP **`203 Non-Authoritative Information`** response status indicates that the request
was successful but the enclosed payload has been modified by a transforming
[proxy](/en-US/docs/Glossary/Proxy_server) from that of the origin server's
[`200`](/en-US/docs/Web/HTTP/Status/200) (`OK`) response .

The `203` response is similar to the value
[`214`](/en-US/docs/Web/HTTP/Headers/Warning#warning_codes), meaning `Transformation
Applied`, of the [`Warning`](/en-US/docs/Web/HTTP/Headers/Warning) header code, which has
the additional advantage of being applicable to responses with any status code.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/203](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/203)

#### Defined in

[http.ts:155](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L155)

___

### NotAcceptable

• **NotAcceptable** = `406`

## 406 Not Acceptable

The HyperText Transfer Protocol (HTTP) **`406 Not Acceptable`** client error response code
indicates that the server cannot produce a response matching the list of acceptable values
defined in the request's proactive [content
negotiation](/en-US/docs/Web/HTTP/Content_negotiation) headers, and that the server is
unwilling to supply a default representation.

Proactive content negotiation headers include:

In practice, this error is very rarely used. Instead of responding using this error code,
which would be cryptic for the end user and difficult to fix, servers ignore the relevant
header and serve an actual page to the user. It is assumed that even if the user won't be
completely happy, they will prefer this to an error code.

If a server returns such an error status, the body of the message should contain the list of
the available representations of the resources, allowing the user to choose among them.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/406](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/406)

#### Defined in

[http.ts:528](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L528)

___

### NotExtended

• **NotExtended** = `510`

## 510 Not Extended

The HyperText Transfer Protocol (HTTP) **`510 Not Extended`** response status code is sent
in the context of the HTTP Extension Framework, defined in [RFC
2774](https://datatracker.ietf.org/doc/html/rfc2774).

In that specification a client may send a request that contains an extension declaration,
that describes the extension to be used. If the server receives such a request, but any
described extensions are not supported for the request, then the server responds with the
510 status code.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/510](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/510)

#### Defined in

[http.ts:1001](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L1001)

___

### NotFound

• **NotFound** = `404`

## 404 Not Found

The HTTP **`404 Not Found`** response status code indicates that the server cannot find the
requested resource. Links that lead to a 404 page are often called broken or dead links and
can be subject to [link rot](https://en.wikipedia.org/wiki/Link_rot).

A 404 status code only indicates that the resource is missing: not whether the absence is
temporary or permanent. If a resource is permanently removed, use the
[`410`](/en-US/docs/Web/HTTP/Status/410) (Gone) status instead.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404)

#### Defined in

[http.ts:491](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L491)

___

### NotImplemented

• **NotImplemented** = `501`

## 501 Not Implemented

The HyperText Transfer Protocol (HTTP) **`501 Not Implemented`** server error response code
means that **the server does not support the functionality required to fulfill the request**.

This status can also send a [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After)
header, telling the requester when to check back to see if the functionality is supported by then.

`501` is the appropriate response when the server does not recognize the request method and
is incapable of supporting it for any resource. The only methods that servers are required
to support (and therefore that must not return `501`) are
[`GET`](/en-US/docs/Web/HTTP/Methods/GET) and [`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD).

If the server *does* recognize the method, but intentionally does not support it, the
appropriate response is [`405 Method Not Allowed`](/en-US/docs/Web/HTTP/Status/405).

**Note:**

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/501](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/501)

#### Defined in

[http.ts:881](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L881)

___

### NotModified

• **NotModified** = `304`

## 304 Not Modified

The HTTP **`304 Not Modified`** client redirection response code indicates that there is no
need to retransmit the requested resources. It is an implicit redirection to a cached
resource. This happens when the request method is [safe](/en-US/docs/Glossary/Safe/HTTP),
like a [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or a
[`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) request, or when the request is conditional and
uses a [`If-None-Match`](/en-US/docs/Web/HTTP/Headers/If-None-Match) or a
[`If-Modified-Since`](/en-US/docs/Web/HTTP/Headers/If-Modified-Since) header.

The equivalent [`200`](/en-US/docs/Web/HTTP/Status/200) `OK` response would have included
the headers [`Cache-Control`](/en-US/docs/Web/HTTP/Headers/Cache-Control),
[`Content-Location`](/en-US/docs/Web/HTTP/Headers/Content-Location),
[`Date`](/en-US/docs/Web/HTTP/Headers/Date), [`ETag`](/en-US/docs/Web/HTTP/Headers/ETag),
[`Expires`](/en-US/docs/Web/HTTP/Headers/Expires), and [`Vary`](/en-US/docs/Web/HTTP/Headers/Vary).

**Note:** Many [developer tools' network panels](/en-US/docs/Tools/Network_Monitor) of
browsers create extraneous requests leading to `304` responses, so that access to the local
cache is visible to developers.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304)

#### Defined in

[http.ts:336](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L336)

___

### Ok

• **Ok** = `200`

## 200 OK

The HTTP **`200 OK`** success status response code indicates that the request has succeeded.
A 200 response is cacheable by default.

The meaning of a success depends on the HTTP request method:

The successful result of a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) or a
[`DELETE`](/en-US/docs/Web/HTTP/Methods/DELETE) is often not a `200` `OK` but a
[`204`](/en-US/docs/Web/HTTP/Status/204) `No Content` (or a
[`201`](/en-US/docs/Web/HTTP/Status/201) `Created` when the resource is uploaded for the first time).

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

#### Defined in

[http.ts:106](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L106)

___

### PartialContent

• **PartialContent** = `206`

## 206 Partial Content

The HTTP **`206 Partial Content`** success status response code indicates that the request
has succeeded and the body contains the requested ranges of data, as described in the
[`Range`](/en-US/docs/Web/HTTP/Headers/Range) header of the request.

If there is only one range, the [`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type)
of the whole response is set to the type of the document, and a
[`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) is provided.

If several ranges are sent back, the
[`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) is set to `multipart/byteranges`
and each fragment covers one range, with
[`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) and
[`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) describing it.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206)

#### Defined in

[http.ts:204](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L204)

___

### PayloadTooLarge

• **PayloadTooLarge** = `413`

## 413 Payload Too Large

The HTTP **`413 Payload Too Large`** response status code indicates that the request entity
is larger than limits defined by server; the server might close the connection or return a
[`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header field.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/413](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/413)

#### Defined in

[http.ts:638](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L638)

___

### PaymentRequired

• **PaymentRequired** = `402`

## 402 Payment Required

**Experimental:** **This is an [experimental
technology](/en-US/docs/MDN/Guidelines/Conventions_definitions#experimental)** Check the
[Browser compatibility table](#browser_compatibility) carefully before using this in production.

The HTTP **`402 Payment Required`** is a nonstandard response status code that is reserved
for future use. This status code was created to enable digital cash or (micro) payment
systems and would indicate that the requested content is not available until the client
makes a payment.

Sometimes, this status code indicates that the request cannot be processed until the client
makes a payment. However, no standard use convention exists and different entities use it in
different contexts.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402)

#### Defined in

[http.ts:462](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L462)

___

### PermanentRedirect

• **PermanentRedirect** = `308`

## 308 Permanent Redirect

The HyperText Transfer Protocol (HTTP) **`308 Permanent Redirect`** redirect status response
code indicates that the resource requested has been definitively moved to the URL given by
the [`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers. A browser redirects to this
page and search engines update their links to the resource (in 'SEO-speak', it is said that
the 'link-juice' is sent to the new URL).

The request method and the body will not be altered, whereas
[`301`](/en-US/docs/Web/HTTP/Status/301) may incorrectly sometimes be changed to a
[`GET`](/en-US/docs/Web/HTTP/Methods/GET) method.

**Note:** Some Web applications may use the `308 Permanent Redirect` in a non-standard way
and for other purposes. For example, Google Drive uses a `308 Resume Incomplete` response to
indicate to the client when an incomplete upload stalled. (See [Perform a resumable
download](https://developers.google.com/drive/v3/web/manage-uploads#resumable) on Google
Drive documentation.)

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308)

#### Defined in

[http.ts:408](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L408)

___

### PreconditionFailed

• **PreconditionFailed** = `412`

## 412 Precondition Failed

The HyperText Transfer Protocol (HTTP) **`412 Precondition Failed`** client error response
code indicates that access to the target resource has been denied. This happens with
conditional requests on methods other than [`GET`](/en-US/docs/Web/HTTP/Methods/GET) or
[`HEAD`](/en-US/docs/Web/HTTP/Methods/HEAD) when the condition defined by the
[`If-Unmodified-Since`](/en-US/docs/Web/HTTP/Headers/If-Unmodified-Since) or
[`If-None-Match`](/en-US/docs/Web/HTTP/Headers/If-None-Match) headers is not fulfilled. In
that case, the request, usually an upload or a modification of a resource, cannot be made
and this error response is sent back.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412)

#### Defined in

[http.ts:627](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L627)

___

### PreconditionRequired

• **PreconditionRequired** = `428`

## 428 Precondition Required

The HTTP **`428 Precondition Required`** response status code indicates that the server
requires the request to be [conditional](/en-US/docs/Web/HTTP/Conditional_requests).

Typically, this means that a required precondition header, such as
[`If-Match`](/en-US/docs/Web/HTTP/Headers/If-Match), **is missing**.

When a precondition header is **not matching** the server side state, the response should be
[`412`](/en-US/docs/Web/HTTP/Status/412) `Precondition Failed`.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/428](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/428)

#### Defined in

[http.ts:783](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L783)

___

### Processing

• **Processing** = `102`

## Processing

**[WebDAV](https://developer.mozilla.org/en-US/docs/Glossary/WebDAV)**

A WebDAV request may contain many sub-requests involving file operations, requiring a long
time to complete the request.

This code indicates that the server has received and is processing the request, but no
response is available yet.

This prevents the client from timing out and assuming the request was lost.

#### Defined in

[http.ts:78](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L78)

___

### ProxyAuthenticationRequired

• **ProxyAuthenticationRequired** = `407`

## 407 Proxy Authentication Required

The HTTP **`407 Proxy Authentication Required`** client error status response code indicates
that the request has not been applied because it lacks valid authentication credentials for
a [proxy server](/en-US/docs/Glossary/Proxy_server) that is between the browser and the
server that can access the requested resource.

This status is sent with a
[`Proxy-Authenticate`](/en-US/docs/Web/HTTP/Headers/Proxy-Authenticate) header that contains
information on how to authorize correctly.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/407](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/407)

#### Defined in

[http.ts:544](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L544)

___

### RangeNotSatisfiable

• **RangeNotSatisfiable** = `416`

## 416 Range Not Satisfiable

The HyperText Transfer Protocol (HTTP) **`416 Range Not Satisfiable`** error response code
indicates that a server cannot serve the requested ranges. The most likely reason is that
the document doesn't contain such ranges, or that the
[`Range`](/en-US/docs/Web/HTTP/Headers/Range) header value, though syntactically correct,
doesn't make sense.

The `416` response message contains a
[`Content-Range`](/en-US/docs/Web/HTTP/Headers/Content-Range) indicating an unsatisfied
range (that is a `'*'`) followed by a `'/'` and the current length of the resource. E.g.
`Content-Range: bytes *​/12777`

Faced with this error, browsers usually either abort the operation (for example, a download
will be considered as non-resumable) or ask for the whole document again.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/416](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/416)

#### Defined in

[http.ts:686](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L686)

___

### RequestHeaderFieldsTooLarge

• **RequestHeaderFieldsTooLarge** = `431`

## 431 Request Header Fields Too Large

The HTTP **`431 Request Header Fields Too Large`** response status code indicates that the
server refuses to process the request because the request's [HTTP
headers](/en-US/docs/Web/HTTP/Headers) are too long. The request *may* be resubmitted after
reducing the size of the request headers.

431 can be used when the **total size** of request headers is too large, or when a
**single** header field is too large. To help those running into this error, indicate which
of the two is the problem in the response body — ideally, also include which headers are too
large. This lets users attempt to fix the problem, such as by clearing their cookies.

Servers will often produce this status if:

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/431](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/431)

#### Defined in

[http.ts:815](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L815)

___

### RequestTimeout

• **RequestTimeout** = `408`

## 408 Request Timeout

The HyperText Transfer Protocol (HTTP) **`408 Request Timeout`** response status code means
that the server would like to shut down this unused connection. It is sent on an idle
connection by some servers, *even without any previous request by the client*.

A server should send the "close" [`Connection`](/en-US/docs/Web/HTTP/Headers/Connection)
header field in the response, since `408` implies that the server has decided to close the
connection rather than continue waiting.

This response is used much more since some browsers, like Chrome, Firefox 27+, and IE9, use
HTTP pre-connection mechanisms to speed up surfing.

**Note:** some servers merely shut down the connection without sending this message.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408)

#### Defined in

[http.ts:564](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L564)

___

### ResetContent

• **ResetContent** = `205`

## 205 Reset Content

The HTTP **`205 Reset Content`** response status tells the client to reset the document
view, so for example to clear the content of a form, reset a canvas state, or to refresh the UI.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205)

#### Defined in

[http.ts:183](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L183)

___

### SeeOther

• **SeeOther** = `303`

## 303 See Other

The HyperText Transfer Protocol (HTTP) **`303 See Other`** redirect status response code
indicates that the redirects don't link to the newly uploaded resources, but to another page
(such as a confirmation page or an upload progress page). This response code is usually sent
back as a result of [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) or
[`POST`](/en-US/docs/Web/HTTP/Methods/POST). The method used to display this redirected page
is always [`GET`](/en-US/docs/Web/HTTP/Methods/GET).

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303)

#### Defined in

[http.ts:311](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L311)

___

### ServiceUnavailable

• **ServiceUnavailable** = `503`

## 503 Service Unavailable

The HyperText Transfer Protocol (HTTP) **`503 Service Unavailable`** server error response
code indicates that the server is not ready to handle the request.

Common causes are a server that is down for maintenance or that is overloaded. This response
should be used for temporary conditions and the
[`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) HTTP header should, if possible,
contain the estimated time for the recovery of the service.

**Note:** together with this response, a user-friendly page explaining the problem should be sent.

Caching-related headers that are sent along with this response should be taken care of, as a
503 status is often a temporary condition and responses shouldn't usually be cached.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503)

#### Defined in

[http.ts:916](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L916)

___

### SwitchProxy

• **SwitchProxy** = `306`

## Switch Proxy

Originally meant "Subsequent requests should use the specified proxy".

**`deprecated`** No longer used

**`since`** HTTP/1.1

#### Defined in

[http.ts:360](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L360)

___

### SwitchingProtocols

• **SwitchingProtocols** = `101`

## 101 Switching Protocols

The HTTP **`101 Switching Protocols`** response code indicates the protocol the server is
switching to as requested by a client which sent the message including the
[`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) request header.

The server includes in this response an [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade)
response header to indicate the protocol it switched to. The process is described in detail
in the article [Protocol upgrade mechanism](/en-US/docs/Web/HTTP/Protocol_upgrade_mechanism).

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101)

#### Defined in

[http.ts:63](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L63)

___

### TemporaryRedirect

• **TemporaryRedirect** = `307`

## 307 Temporary Redirect

[HTTP](/en-US/docs/Glossary/HTTP) **`307 Temporary Redirect`** redirect status response code
indicates that the resource requested has been temporarily moved to the URL given by the
[`Location`](/en-US/docs/Web/HTTP/Headers/Location) headers.

The method and the body of the original request are reused to perform the redirected
request. In the cases where you want the method used to be changed to
[`GET`](/en-US/docs/Web/HTTP/Methods/GET), use [`303 See
Other`](/en-US/docs/Web/HTTP/Status/303) instead. This is useful when you want to give an
answer to a [`PUT`](/en-US/docs/Web/HTTP/Methods/PUT) method that is not the uploaded
resources, but a confirmation message (like "You successfully uploaded XYZ").

The only difference between `307` and [`302`](/en-US/docs/Web/HTTP/Status/302) is that `307`
guarantees that the method and the body will not be changed when the redirected request is
made. With `302`, some old clients were incorrectly changing the method to
[`GET`](/en-US/docs/Web/HTTP/Methods/GET): the behavior with non-`GET` methods and `302` is
then unpredictable on the Web, whereas the behavior with `307` is predictable. For `GET`
requests, their behavior is identical.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307)

#### Defined in

[http.ts:385](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L385)

___

### TooManyRequests

• **TooManyRequests** = `429`

## 429 Too Many Requests

The HTTP **`429 Too Many Requests`** response status code indicates the user has sent too
many requests in a given amount of time ("rate limiting").

A [`Retry-After`](/en-US/docs/Web/HTTP/Headers/Retry-After) header might be included to this
response indicating how long to wait before making a new request.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429)

#### Defined in

[http.ts:796](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L796)

___

### URITooLong

• **URITooLong** = `414`

## 414 URI Too Long

The HTTP **`414 URI Too Long`** response status code indicates that the URI requested by the
client is longer than the server is willing to interpret.

There are a few rare conditions when this might occur:

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/414](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/414)

#### Defined in

[http.ts:650](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L650)

___

### Unauthorized

• **Unauthorized** = `401`

## 401 Unauthorized

The HyperText Transfer Protocol (HTTP) **`401 Unauthorized`** response status code indicates
that the client request has not been completed because it lacks valid authentication
credentials for the requested resource.

This status code is sent with an HTTP
[`WWW-Authenticate`](/en-US/docs/Web/HTTP/Headers/WWW-Authenticate) response header that
contains information on how the client can request for the resource again after prompting
the user for authentication credentials.

This status code is similar to the [`403 Forbidden`](/en-US/docs/Web/HTTP/Status/403) status
code, except that in situations resulting in this status code, user authentication can allow
access to the resource.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401)

#### Defined in

[http.ts:442](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L442)

___

### UnavailableForLegalReasons

• **UnavailableForLegalReasons** = `451`

## 451 Unavailable For Legal Reasons

The HyperText Transfer Protocol (HTTP) **`451 Unavailable For Legal Reasons`** client error
response code indicates that the user requested a resource that is not available due to
legal reasons, such as a web page for which a legal action has been issued.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/451](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/451)

#### Defined in

[http.ts:826](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L826)

___

### UnprocessableEntity

• **UnprocessableEntity** = `422`

## 422 Unprocessable Entity

The HyperText Transfer Protocol (HTTP) **`422 Unprocessable Entity`** response status code
indicates that the server understands the content type of the request entity, and the syntax
of the request entity is correct, but it was unable to process the contained instructions.

**Warning:** The client should not repeat this request without modification.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422)

#### Defined in

[http.ts:735](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L735)

___

### UnsupportedMediaType

• **UnsupportedMediaType** = `415`

## 415 Unsupported Media Type

The HTTP **`415 Unsupported Media Type`** client error response code indicates that the
server refuses to accept the request because the payload format is in an unsupported format.

The format problem might be due to the request's indicated
[`Content-Type`](/en-US/docs/Web/HTTP/Headers/Content-Type) or
[`Content-Encoding`](/en-US/docs/Web/HTTP/Headers/Content-Encoding), or as a result of
inspecting the data directly.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/415](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/415)

#### Defined in

[http.ts:665](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L665)

___

### UpgradeRequired

• **UpgradeRequired** = `426`

## 426 Upgrade Required

The HTTP **`426 Upgrade Required`** client error response code indicates that the server
refuses to perform the request using the current protocol but might be willing to do so
after the client upgrades to a different protocol.

The server sends an [`Upgrade`](/en-US/docs/Web/HTTP/Headers/Upgrade) header with this
response to indicate the required protocol(s).

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/426](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/426)

#### Defined in

[http.ts:767](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L767)

___

### UseProxy

• **UseProxy** = `305`

## Use Proxy

The requested resource is available only through a proxy, the address for which is provided
in the response.

Many HTTP clients (such as Mozilla and Internet Explorer) do not correctly handle responses
with this status code, primarily for security reasons.

**`deprecated`** Due to security concerns regarding in-band configuration of a proxy

**`since`** HTTP/1.1

#### Defined in

[http.ts:350](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L350)

___

### VariantAlsoNegotiates

• **VariantAlsoNegotiates** = `506`

## 506 Variant Also Negotiates

The HyperText Transfer Protocol (HTTP) **`506 Variant Also Negotiates`** response status
code may be given in the context of Transparent Content Negotiation (see [RFC
2295](https://datatracker.ietf.org/doc/html/rfc2295)). This protocol enables a client to
retrieve the best variant of a given resource, where the server supports multiple variants.

The **`Variant Also Negotiates`** status code indicates an internal server configuration
error in which the chosen variant is itself configured to engage in content negotiation, so
is not a proper negotiation endpoint.

**`see`** [https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/506](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/506)

#### Defined in

[http.ts:957](https://github.com/Luke-zhang-04/utils/blob/6e5e473/src/http.ts#L957)
