# NATS Connection

| Metadata | Value                |
| -------- | -------------------- |
| Date     | 2023-10-12           |
| Author   | @Jarema              |
| Status   | Implemented          |
| Tags     | client, server, spec |

| Revision | Date       | Author    | Info                                         |
| -------- | ---------- | --------- | -------------------------------------------- |
| 1        | 2023-10-12 | @Jarema   | Initial draft                                |
| 2        | 2024-6-24  | @aricart  | Added protocol error section                 |
| 3        | 2024-9-30  | @Jarema   | Add connection Statistics                    |
| 4        | 2025-11-05 | @piotrpio | Add custom server pool and reconnect handler |
| 5        | 2026-10-16 | @yordis   | Propose credential refresh without reconnect |

## Summary

This document describes how clients connect to the NATS server or NATS cluster.
That includes topics like:

- connection process
- reconnect
- tls
- discoverability of other nodes in a cluster

## Motivation

Ensuring a consistent way how Clients establish and maintain connection with the
NATS server and provide consistent and predictable behaviour across the
ecosystem.

## Guide-level Explanation

### Establishing the connection

**TODO** Add WebSocket flow.

#### Minimal example

1. Clients initiate a network connection to the Server.
2. Server responds with [INFO][INFO] json.
3. Client sends [CONNECT][CONNECT] json.
4. Clients and Server start to exchange PING/PONG messages to detect if the
   connection is alive.

**Note** If clients sets `protocol` field in [Connect][Connect] to equal or
greater than 1, Server can send subsequent [INFO][INFO] on a ongoing connection.
Client needs to handle them appropriately and update server lists and server
info.

#### Auth flow

TODO

#### TLS

There are two flows available in the Server that enable TLS.

##### Standard NATS TLS (Explicit TLS)

This method is available in all NATS Server versions.

1. Clients initiate a network connection to the Server.
2. Server responds with [INFO][INFO] json.
3. If Server [INFO][INFO] contains `tls_required` set to `true`, or the client
   has a tls requirement set to `true`, the client performs a TLS upgrade.
4. Client sends [CONNECT][CONNECT] json.
5. Clients and Server start to exchange PING/PONG messages to detect if the
   connection is alive.

##### TLS First (Implicit TLS)

This method has been available since NATS Server 2.10.4

There are two prerequisites to use this method:

1. Server config has enabled `handshake_first` field in the `tls` block.
2. The client has set the `tls_first` option set to true.

**handshake_first** has those possible values:

- **`false`**: handshake first is disabled. Default value
- `true`: handshake first is enabled and enforced. Clients that do not use this
  flow will fail to connect.
- `duration` (i.e. 2s): a hybrid mode that will wait a given time, allowing the
  client to follow the `tls_first` flow. After the duration has expired, `INFO`
  is sent, enabling standard client TLS flow.
- `auto`: same as above, with some default value. By default it waits 50ms for
  TLS upgrade before sending the [INFO][INFO].

The flow itself is flipped. TLS is established before the Server sends INFO:

1. Client initiate a network connection to the Server.
2. Client upgrades the connection to TLS.
3. Server sends [INFO][INFO] json.
4. Client sends [CONNECT][CONNECT] json.
5. Client and Server start to exchange PING/PONG messages to detect if the
   connection is alive.

### Servers discovery

**Note**: Server will send back the info only

When Server sends back [INFO][INFO]. It may contain additional URLs to which the
client can make connection attempts. The client should store those URLs and use
them in the Reconnection Strategy.

A client should have an option to turn off using advertised URLs. By default,
those URLs are used.

**TODO**: Add more in-depth explanation how topology discovery works.

### Credential Refresh Without Reconnect (Proposed)

> [!NOTE]
> This section is a proposal under discussion. Clients must check the
> connected server's capabilities before attempting a refresh.

#### Why

User JWTs are often short-lived, and permissions are frequently granted or
revoked by issuing a new JWT. An [on-demand reconnect](#on-demand-reconnect)
can load the new JWT, but it drops the connection, repeats any TLS handshake,
and fires disconnect and reconnect events in the application. The client
must resubscribe and resume its consumers. It can miss Core NATS messages
until its subscriptions are active again.

Applications want to rotate an expiring JWT before the server sends
`User Authentication Expired`, and to apply a JWT with new permissions, without
paying that cost.

For example, a client subscribes to `room.a` and `room.b`. Its new JWT allows
only `room.b` and `room.c`. On refresh, the server removes `room.a` and keeps
`room.b` active with the same subscription ID. The client sends a new `SUB`
only if it wants to receive messages on `room.c`.

#### Current server behavior

The server already processes a `CONNECT` sent on an established client
connection, any number of times, with no limit per connection (MQTT rejects a
second `CONNECT`). Since v2.14.0 (nats-server `2d4e3abc`) a subsequent
`CONNECT` also clears the previous subscriptions. This behavior is
undocumented. On a subsequent `CONNECT` the server:

- Removes every subscription of the connection before authenticating, whether
  or not the account changes, and places the client in the global account until
  authentication completes.
- Runs authentication again with whatever mechanism the `CONNECT` uses. No new
  nonce is issued, so signatures are verified against the nonce from the
  initial `INFO`.
- Decodes the new `CONNECT` on top of the previous options, so fields omitted
  from it keep their previous values.
- On success, rebuilds the account binding, permissions, and limits from the
  new credentials, re-arms the expiration timer, and publishes a new `$SYS`
  connect event. Nothing is sent back except `+OK` in verbose mode.
- On failure, sends `-ERR 'Authorization Violation'` and closes the connection.

Nothing in `INFO` tells a client whether the server supports this.

#### Proposed server behavior

- **Advertise support.** `INFO` carries `jwt_refresh: true` on client
  connections when the server runs in operator mode. The field is present on
  every `INFO`, including asynchronous ones sent on cluster topology changes or
  lame duck mode, because clients replace their stored `INFO` on each one.
  The flag describes the connected server. Other servers in the cluster may
  differ. The server advertises the capability before it knows which user
  will connect, so the flag alone cannot establish eligibility.
- **Identify a refresh.** A subsequent `CONNECT` requests a refresh only
  if it includes `jwt_refresh: true`. The server never inherits this flag
  from an earlier `CONNECT`. If the flag is absent or false, the
  [current behavior](#current-server-behavior) applies.
- **Check eligibility.** Refresh requires protocol 1 or higher and direct
  user JWT authentication in operator mode. The negotiated protocol stays
  fixed. Username and password, tokens, standalone NKeys, custom authentication
  and auth callout are outside this proposal. The server rejects refresh
  for a delegated login or an account with external authorization.
- **Validate the new credentials.** The server requires an explicit user JWT
  and checks it against current account policy. For a non-bearer JWT, the
  server verifies the signature over the initial connection nonce using
  the new JWT's user key.
  A bearer JWT requires no signature when the account permits bearer tokens.
  The server never fills missing refresh credentials from a previous
  `CONNECT` or the WebSocket upgrade cookies.
- **Stay in the same account.** The new JWT may name a different user key
  in the current account. The server updates the authenticated user and
  evaluates permissions under that identity. It never moves the connection
  to the global account during refresh. Changing accounts requires a reconnect.
- **Reject failed authentication.** An ineligible refresh, invalid credentials
  or an account change results in `-ERR 'Authorization Violation'` and a
  closed connection. The client cannot continue under its previous grant.
- **Check the subscription limit.** Before accepting the refresh, the server
  counts only existing subscriptions that the new permissions allow. If the
  count is at or below the new effective limit, the refresh proceeds.
  Otherwise, the server rejects the refresh, sends
  `-ERR 'maximum subscriptions exceeded'` and closes the connection.
  It never drops allowed subscriptions to fit the limit.
- **Keep subscriptions.** The server keeps the existing subscriptions and
  re-evaluates them against the new permissions, the same way it does on a
  configuration reload or an account JWT update. The server removes denied
  subscriptions and sends one [permissions violation](#permissions-violation)
  per removed SID before the refresh acknowledgement. Subscriptions that
  remain allowed never leave the sublist, so queue group membership and
  JetStream consumer interest are preserved for those subscriptions.
- **Acknowledge success.** After a successful refresh with
  `protocol` 1 or greater, the server sends an `INFO` with `connect_info: true`
  carrying the updated connection details, such as `is_system_account`.
  The server sends this acknowledgement only after applying the new
  permissions and limits and removing denied subscriptions.
- **Apply only the new credentials.** Once the new `CONNECT` is accepted:
  - Limits are evaluated against the new credentials.
  - The user expiration is replaced by the new one, and cleared when the new
    JWT has none. An account expiration still applies.
  - A message waiting on a stalled subscriber is not delivered to a
    subscription the refresh removed. Bytes already queued for delivery
    may reach the client after the acknowledgement.
- **Keep the connection identity.** The client ID and connection start time
  stay the same.

The [earlier prototype](https://github.com/nats-io/nats-server/pull/8756)
clears all subscriptions and permits account changes.

#### Proposed client behavior

- Expose an explicit operation on the connection handle, for example:

  ```go
  // RefreshCredentials re-authenticates the current connection without
  // reconnecting. It fails if the server does not advertise jwt_refresh.
  func (nc *Conn) RefreshCredentials(ctx context.Context) error
  ```

- Require `jwt_refresh: true` in the current server's `INFO`, protocol 1 or
  higher and a direct JWT login. If a prerequisite is missing, return a local
  error so the application can use [on-demand reconnect](#on-demand-reconnect).
  Applications using auth callout must take this path even when the initial
  login presents a JWT to the server.
- Keep the nonce from the initial `INFO` independently of subsequent `INFO`
  updates. On reconnect, discard the previous nonce and capability and read
  both from the new connection.
- Obtain the replacement JWT and any required signature before writing.
  A WebSocket client that can only authenticate through cookies must
  reconnect. A local credential or signing error leaves the connection intact.
- Finish the initial handshake, including its `connect_info` update, before
  starting a refresh. Serialize refreshes. Send a complete `CONNECT` with
  the new credentials and unchanged negotiated options, immediately followed
  by `PING`. Set `jwt_refresh: true` only on that `CONNECT`.
- Wait for an `INFO` with `connect_info: true` for this refresh followed by
  the `PONG` for its `PING`. Match `PONG` replies in send order. Earlier
  replies and unrelated `INFO` updates cannot complete the refresh. Apply
  the acknowledged limits, including `max_payload`, before reporting success.
  A timeout after writing `CONNECT` leaves the outcome unknown. Reconnect
  before retrying if the client cannot correlate the outstanding reply.
- Order publishes through the same writer. The server checks publishes
  before the refresh `CONNECT` under the previous permissions and those
  after it under the new permissions if the refresh succeeds. Clients may
  pipeline publishes. Applications that need confirmation before publishing
  must wait for refresh success.
- Treat `-ERR 'Authorization Violation'` as failure. The server closes the
  connection and the normal [Reconnect process](#reconnect-process) applies.
- If the refresh exceeds the subscription limit, the connection closes.
  If a new `SUB` [exceeds the limit](#maximum-subscriptions-exceeded), only
  that `SUB` fails.
- After success, retain allowed subscriptions with their original IDs
  without sending another `SUB`. Fire no disconnect or reconnect events.
  Handle each [removal by SID](#permissions-violation) as it arrives,
  even when no refresh is pending.
- Optionally refresh automatically shortly before the user JWT expires, when the
  credentials source can provide a newer JWT.

#### Security considerations for refresh

The nonce is scoped to the connection. Reusing the existing challenge keeps
the signing flow compatible with subsequent `CONNECT` commands. A signature
can be reused on that connection for the same key. It provides no proof of
freshness for an individual refresh. Protect the connection with TLS and
keep JWTs and signatures out of logs. Reconnect when a fresh challenge is
required.

Changing the user key supports key rotation. The connection ID, retained
subscriptions and already queued deliveries survive that change. Use a new
connection when passing control to another principal that must be isolated
from earlier traffic.

### Reconnection Strategies (In progress)

#### On-Demand reconnect

Client should have a way that allows users to force reconnection process. This
can be useful for refreshing auth or rebalancing clients.

When the server supports it, prefer a
[Credential Refresh](#credential-refresh-without-reconnect-proposed) to apply
new credentials.

When triggered, client will drop connection to the current server and perform
standard reconnection process. That means that all subscriptions and consumers
should be resubscribed and their work resumed after successful reconnect where
all reconnect options are respected.

For most clients, that means having a `reconnect` method on the
Client/Connection handle.

#### Custom server pool

Client should have a way to specify custom server pool for reconnection
attempts. Client should expose an option to disable using advertised servers and
use only the provided pool for reconnection attempts. By default, advertised
servers are merged with the provided pool and used for reconnection attempts.

New pool should be used for all reconnection attempts until the client is
restarted or a new pool is specified. New pool is subject to the same rules as
the default one - randomization unless disabled, max reconnect attempts, etc.

```go
// SetServerPool sets a new server pool for reconnection attempts.
// It replaces any existing pool, including advertised servers.
func (nc *Conn) SetServerPool(servers []string) error
```

#### Reconnect to specific server

Client should expose an option allowing users to select a specific server from
the pool to which the client should attempt to reconnect. This can be achieved
e.g. by a callback invoked on every reconnect attempt, allowing users to
implement custom logic for server selection.

When choosing the server to reconnect to, the client should only consider
servers from the pool (including advertised servers, if not disabled). Current
server pool, together with per-server connection attempt number and the most
up-to-date server INFO should be available to the user when choosing next
server. User should not be able to select a server outside of the pool.

Users should be able to specify whether the client should apply reconnect delay
before attempting to reconnect to the selected server. Depending on client
implementation, client may fall back to default reconnect delay configured on
the connection options.

Example callback-based implementation in Go:

```go
// Return values:
//   - url.URL: The server URL to connect to. Library should enforce that the URL is from the provided servers slice.
//   - time.Duration: Optional reconnect delay before attempting to connect to the selected server. 
//     If zero, reconnect will be attempted immediately.
type ReconnectToServerHandler func([]Server, ServerInfo) (*url.URL, time.Duration)
```

#### Detecting disconnection

There are two methods that clients should use to detect disconnections:

1. Missing two consecutive PONGs from the Server (number of missing PONGs can be
   configured).
2. Handling errors from network connection.

#### Reconnect process

When the client detects disconnection, it starts to reconnect attempts with the
following rules:

1. Immediate reconnect attempt
   - The client attempts to reconnect immediately after finding out it has been
     disconnected.
2. Exponential backoff with jitter
   - When the first reconnect fails, the backoff process should kick in. Default
     Jitter should also be included to avoid thundering herd problems.
3. If the Server returned additional URLs, the client should try reconnecting in
   random order to each Server on the list, unless randomization option is
   disabled in the client [options](#Retain-servers-order).
4. Successful reconnect resets the timers
5. Upon reconnection, clients should resubscribe to all created subscriptions.

If there is any change in the connection state - connected/disconnected, the
client should have some way of notifying the user about it. This can be a
callback function or any other idiomatic mechanism in a given language for
reporting asynchronous events.

**Disconnect buffer** Most clients have a buffer that will aggregate messages on
the client side in case of disconnection. It will fill up the buffer and send
pending messages as soon as connection is restored. If buffer will be filled
before the connection is restored - publish attempts should return error noting
that fact.

## Reference-level Explanation

### Client options

Although clients should provide sensible defaults for handling the connection,
in many cases, it requires some tweaking. The below list defines what can be
changed, what it means, and what the defaults are.

#### Ping interval

**default**: 2 minutes

As the client or server might not know that the connection is severed, NATS has
Ping/Pong protocol. Client can set at what intervals it will send a PING to the
server, expecting PONG. If two consecutive PONGs are missed, connection is
marked as lost triggering reconnect attempt.

It's worth noting that shorter PING intervals can improve responsiveness of the
client to network issues, but it also increases the load on the whole NATS
system and the network itself with each added client.

#### Max Pings Out

**default**: 2

Sets number of allowed outstanding PONG responses for the client PINGs before
marking client as disconnected and triggering reconnect.

#### Retry on failed initial connect

**default: false**

By default, if a client makes a connection attempt, if it fails, `connect`
returns an error. In many scenarios, users might want to allow the first attempt
to fail as long as clients continue the efforts and notify the progress.

When this option is enabled, the client should start the initial connection
process and return the standard NATS connection/client handle while in
background connection attempts are continued.

The client should not wait for the first connection to succeed or fail, as in
some network scenarios, this can take much time. If the first attempt fails, a
standard [Reconnect process] should be performed.

#### Max reconnects

**default: 3 / none

Specifies the number of consecutive reconnect attempts the client will make
before giving up. This is useful for preventing `zombie services` from endlessly
reaching the servers, but it can also be a footgun and surprise for users who do
not expect that the client can give up entirely.

#### Connection timeout

**default 5s**

Specifies how long the client will wait for the network connection to be
established. In some languages, this can hang eternally, and timeout mechanics
might be necessary. In others, the network connection method might have a way to
configure its timeout.

#### Custom reconnect delay

**Default: none**

If fine-grained control over reconnect attempts intervals is needed, this option
allows users to specify one. Implementation should make sense in a given
language. For example, it can be a callback
`fn reconnect(attempt: int) -> Duration`.

#### Disconnect buffer

If given client supports storing messages during disconnect periods, this option
allows to tweak the number of stored messages. It should also allow disable
buffering entirely.

#### Tls required

**default: false** If set, the client enforces the TLS, whether the Server also
requires it or not.

If `tls://` scheme is used in the connection string, this also enforces tls.

#### Ignore advertised servers

**default: false** When connecting to the Server, it may send back a list of
other servers in the cluster of which it is aware. This can be very helpful for
discoverability and removes the need for the client to pass all servers in
`connect`, but it also may be unwanted if, for example, some servers URLs are
unreachable for a given client.

#### Retain servers order

**default: false** By default, if many server addresses are passed in the
connect string or array, the client will try to connect to them in random order.
This helps healthy connection distribution, but if in a specific case list
should be treated as a preference list, randomization may be turned off.

This function can be expressed "enable retaining order" or "disable
randomization" depending on what is more idiomatic in given language.

### Protocol Commands and Grammar

#### INFO

[LINK][LINK]

Send by the Server before or after establishing TLS, depending of flow used. It
contains information about the Server, the nonce, and other server URLs to which
the client can connect.

#### CONNECT

[CONNECT][CONNECT]

Send by the client in response to INFO. Contains information about client,
including optional signature, client version and connection options.

#### Ping Pong

This is a mechanism to detect broken connections that may not be reported by the
network connection in a given language.

If the Server sends `PING`, the client should answer with `PONG`. If the Client
sends `PING`, the Server should answer with `PONG`.

If two (configurable) consecutive `PONGs are missed, the client should treat the
connection as broken, and it should start reconnect attempts.

The default interval for PING is 2 minutes.

### Error Handling (TODO)

The `-ERR` protocol message is an important signal for clients about things that
are incorrect from the perspective of Permissions or Authorization.

A note about implementation - the current format of the errors is simple, but
messages are not typed in a way that is simple for clients to understand what
should happen - in many cases the server will disconnect th client. In other
cases it is just a runtime error that an update in configuration at runtime may
re-enable the client to do what was rejected previously. However, the client has
no way to know whether the server will disconnect it or not.

In cases where the error is surfaced during connection it creates the nuance
that it is difficult for the client to know if the error is recoverable (simply
attempt to reconnect later) or not. In some cases a client connection will never
resolve unless the number of maximum reconnect attempts is specified.

#### Permissions Violation

`Permissions Violation` means that the client tried to publish or subscribe on a
subject for which it has no permissions. This type of error can happen or
surface at any time, as changes to permissions intentionally or not can happen.
This means that even if the subscription has been working, it is possible that
it will not in the future if the permissions are altered.

The message will include `/(Publish|Subscription) to (\S+)/` this will indicate
whether the error is related to a publish or subscription operation. Note that
you should be careful in how you write your matchers as the message could change
slightly or sport additional information (as you'll see below).

For publish permission errors, it's hard to notify the client at the point of
failure unless the client is synchronous. But the standard async error
notification should be sufficient. In the case of request reply, since there's a
subscription handling the response, this means that you can search subscriptions
related to request and reply subjects, and notify them via the response
mechanism for the request depending on the type of operation that was rejected.

When a permission change removes an existing subscription, the server MUST
send one error per removed subscription ID (SID), even when several
subscriptions share a subject and queue. The queue name appears only for
queue subscriptions. Errors may arrive in any order.

```text
-ERR 'Permissions Violation for Subscription to "room.a" (sid "7")'
-ERR 'Permissions Violation for Subscription to "room.a" using queue "workers" (sid "8")'
```

Process these errors whenever they arrive, including when the server
initiates a change. Treat the quoted SID as an opaque string scoped to the
connection that received the error. Look up that SID and verify the subject
and queue, including the absence of a queue. If the SID is unknown or the
details disagree, report the error without closing another subscription.

Only when the error omits the SID, as can happen for a rejected `SUB` or
with an older server, fall back to the first matching subscription by
subject and queue. These fields alone cannot distinguish duplicates.

A subscription permission error is _terminal_ for the identified
subscription. Wake waiting readers with the error, notify the subscription's
error handler if present and exclude the subscription from reconnect replay.
Leave all other subscriptions active. Restoring permission does not restore
interest. The application must subscribe again.

It is also useful to have some sort of Promise/Future/etc that will get resolved
when a subscription closes (will not yield any more messages) - The
Promise/Future can resolve to an error or void (not thrown) which the client can
inspect for the reason if any why the subscription closed. Throwing an error is
discouraged, as this would create a possibility of crashing the client. Clients
can then use this information to perform their own error handling which may
require taking the service offline if the subscription is vital for its
operation.

Note that regardless of a localized error handling mechanism, you should also
notify the async error handler as you don't know exactly where the client code
is looking for errors.

#### Authorization Violation

`Authorization Violation` is sent whenever the credentials for a client are not
accepted. This is followed by a server initiated disconnect. Clients will
normally reconnect (depending on their connection options). If the client
closes, this should be reported as the last error.

#### User Authentication Expired

`User Authentication Expired` protocol error happens whenever credentials for
the client expire while the client is connected to the server. It is followed by
a server disconnect. This error should be notified in the async handler. On
reconnect the client is going to be rejected with `Authorization Violation` and
follow its reconnect logic.

A client that supports
[Credential Refresh](#credential-refresh-without-reconnect-proposed) can avoid
this error by refreshing before the user JWT expires.

#### Account Expiration

`Account Authentication Expired` is sent whenever the account JWT expires and a
client for the account is connected. This will result in a disconnect initiated
by the server. On reconnect the client will be rejected with
`Authorization Violation` until the account configuration is refreshed on the
server. The client will follow its reconnect logic.

#### Secure Connection - TLS Required

`Secure Connection - TLS Required` is sent if the client is trying to connect on
a server that requires TLS.

> [!IMPORTANT]
> The client should have done extensive ServerInfo investigation
> and determined that this would have been a failure when initiating the
> connection.

#### Maximum Number of Connections

`maximum connections exceeded` server limit on number of connections reached.
Server will send to the client the `-ERR maximum connections exceeded`, client
possibly go in reconnect loop.

The server can also send
`Connection throttling is active. Please try again later.` when too many TLS
connections are in progress. This should be treated as
`maximum connections exceeded` or reworked on the server to send this error
instead. Note that this can happen if when the tls server option
[`connection_rate_limit`](https://github.com/nats-io/nats-server/blob/main/server/opts.go#L4557)
is set.

#### Max Payload Violation

`Maximum Payload Violation` is sent to the client if it attempts to publish more
data than it is allowed by `max_payload`. The server will disconnect the client
after sending the protocol error. Note that clients should test payload sizes
and fail publishes that exceed the server configuration, as this allow the error
to be localized when possible to the user code that caused the error.

#### Maximum Subscriptions Exceeded

`maximum subscriptions exceeded` is sent to the client if attempts to create
more subscriptions than it the account is allowed. The error is not terminal to
the connection.

#### User Authentication Revoked

`User Authentication Revoked` this is reported when an account is updated and
the user is revoked in the account. On connects where the user is already
revoked, it is just an `Authorization Error`. On actual experimentation, the
client never saw `User Authentication Revoked`, and instead was just
disconnected. Reconnect was greeted with a `Authorization Error`.

#### Invalid Client Protocol

`invalid client protocol` sent to the client if the protocol version from the
client doesn't match. Client is disconnected when this error is sent.

> [!NOTE]
> Currently, this is not a concern since presumably, a server will be
> able to deal with protocol version 1 when protocol upgrades.

#### No Responders Requires Headers

`no responders requires headers support` sent if the client requests no
responder, but rejects headers. Client is disconnected when this error is sent.
Current clients hardcode `headers: true`, so this error shouldn't be seen by
clients.

> [!IMPORTANT]
> `headers` connect option shouldn't be exposed by the clients -
> this is a holdover from when clients opted in to `headers`.

#### Failed Account Registration

`Failed Account Registration` an internal error while registering an account.
(Looking for reproducible test).

#### Invalid Publish Subject

`Invalid Publish Subject` (this requires the server in pedantic mode). Client is
not disconnected when this error is sent. Note that for subscribe operations,
depending on the separator (space) you may inadvertently specify a queue. In
such cases there will be no error, your subscription will simply be part of a
queue. If multiple spaces or some other variant, the server will treat it as a
protocol error.

#### Unknown Protocol Operation

`Unknown Protocol Operation` this error is sent if the server doesn't understand
a command. This is followed by a disconnect.

#### Other Errors (not necessarily seen by the client)

- `maximum account active connections exceeded` not notified to the client, the
  client connecting will be disconnected (seen as a connection refused.)

### Client Statistics
Clients should implement statistics gathered throughout the lifetime of the client (persisted between connections):

#### Bytes In
Should account for everything received from the server, a record of bytes received on the socket.

#### Bytes Out
Should account for everything sent to the server, a record of bytes sent on the socket.

#### Messages In
Every message (`MSG` and `HMSG`) received from the server.

#### Messages out
Every message (`PUB` and `HPUB`) sent to the server.

#### Connects / Reconnects
Total number of connections (first connection and any successful reconnection) or reconnections made by client.
We allow both variants here, as languages have some variance in how they handle connections around option `retry_on_failed_connect`.

#### Handling inconsistencies across clients

As `Statistics` has been added before we had a concept of ADRs and parity, each client differs in what and how it counts.
To achieve parity without introducing breaking changes, new fields should use appropriate names.
For example, Go could add `TotalBytesIn` and `TotalBytesOut`.
Old fields should be kept with added comments describing what they are counting.

### Security Considerations

Discuss any additional security considerations pertaining to the TLS
implementation and connection handling.

## Future Possibilities

Smart Reconnection could be a potential big improvement.

[INFO]: https://beta-docs.nats.io/ref/protocols/client#info
[CONNECT]: https://beta-docs.nats.io/ref/protocols/client#connect
