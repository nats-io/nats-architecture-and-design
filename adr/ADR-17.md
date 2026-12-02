# Ordered Consumer

| Metadata | Value             |
|----------|-------------------|
| Date     | 2021-09-29        |
| Author   | @scottf           |
| Status   | Implemented       |
| Tags     | jetstream, client |

| Revision | Date       | Author          | Info                                                                                         |
|----------|------------|-----------------|----------------------------------------------------------------------------------------------|
| 1        | 2021-09-29 | @scottf         | Initial design                                                                               |
| 2        | 2026-11-24 | @MauriceVanVeen | Rewrite for conformance testing: add pull, specify gap detection, recovery and configuration |

## Context and Problem Statement

An application often needs to read a stream, or a part of it matching a filter, in order
and without missing a message, without acknowledging each message and without keeping
durable state on the server. An ordered consumer gives it that: the client reads through
an ephemeral consumer, checks every message, and when it sees a gap or loses the consumer,
replaces it with one that starts right after the last message it accepted. The behavior is
the same in push mode, where the server sends messages to a deliver subject, and in pull
mode, where the client asks for them with pull requests.

An ordered consumer delivers messages in order, but despite its name it is meant for
reading a stream quickly, not for job processing. It does not redeliver a message the
application failed to process, and the server keeps no record of how far it has read, so
an application that restarts has to start it again from a stream sequence it saved itself.
Ordered job processing should use a durable consumer with `ack_policy: explicit` and
`max_ack_pending: 1` instead.

An ordered consumer also expects the application to handle each message quickly. In push
mode flow control only slows the server down: the client answers a stalled heartbeat at
once, so the server keeps sending while the application is busy. Messages can pile up in
the client, and if it drops some once it reaches its pending limits, that is a gap that
makes it recreate the consumer, which repeats for as long as the application stays slow.
An application that does take time per message and still uses an ordered consumer should
use pull mode, so the client only asks for messages it is ready to process.

## Design

### Configuration

The user can provide:

- `filter_subjects`. A list of one entry is sent as `filter_subject`, and a list of more
  entries as `filter_subjects` as given, so the server rejects an empty entry in it. A
  list without entries counts as not provided, and so does an empty filter where the
  client takes a single filter instead of a list.
- `deliver_policy`, `opt_start_seq` and `opt_start_time`, sent as given. With
  `last_per_subject` and no filter, the client sends the filter `>`.
- `replay_policy`, `headers_only` and `metadata`.
- `inactive_threshold`. In pull mode the default is 5 minutes: no pull request is
  outstanding between reads, and without it the server removes the consumer after its own
  short default for ephemeral consumers. In push mode there is no default, since the
  subscription on the deliver subject keeps the consumer active while the client is
  connected.
- `idle_heartbeat`, default 5 seconds, or for a continuous read the default of ADR-37's
  consume; set on the consumer in push mode and on each pull request in pull mode.
- A name prefix, default a random unique value such as a NUID. The client names the
  consumers it creates `<prefix>_<n>`, where `n` starts at 1 and increments by 1 for each
  recreation.
- The maximum recreation attempts, default no limit; a negative value is an error the
  client detects itself, since this setting never reaches the server.

The client sets `ack_policy: none`, `mem_storage: true` and `num_replicas: 1`, and in push
mode `flow_control: true` and the deliver subject. The user may provide one of these
settings only with the value the client sets; another value, a deliver subject,
`flow_control` in pull mode, a consumer name or durable name, binding to an existing
consumer and joining a queue group are an error, which the client detects itself before it
sends any consumer create request. Any other setting the client accepts is sent to the
server as given, and the server decides whether it is valid. A zero, empty or `false`
value of any setting counts as not provided, and so does an enumerated setting equal to
its default (`deliver_policy: all`, `replay_policy: instant`, `ack_policy: none`). For a
setting that is not provided and has no value in this section, what the client sends is up
to it, as long as the consumer still delivers every message the provided settings select,
with the same content.

The client creates the first consumer when the ordered consumer is created, and creates
every consumer with a create-or-update request. If creating the first one fails, creating
the ordered consumer is an error.

### Pull reads

A client offers some or all of ADR-37's read methods on a pull ordered consumer: Fetch,
Next and Consume. Consume is the continuous read below, and Next is a Fetch with a batch
of 1, so every rule about fetches holds for it.

A pull ordered consumer is read either continuously or by fetches; the first read decides
which, even when it is an error. A read of the other kind, or a second continuous read, is
an error, also once the continuous read stopped. Starting a fetch while another runs is an
error.

A fetch takes a batch, a byte limit, an `expires` and no-wait as read options; a
continuous read takes a batch, a byte limit and an `expires`, and sends its pull requests
as ADR-37's consume does. `idle_heartbeat` is set on the ordered consumer; a client may
also take it per read, and then that is the provided value. Every pull request carries an
`expires`, by default 30 seconds, and the `idle_heartbeat`, except a no-wait fetch's,
which carries `no_wait: true` instead of either. When no `idle_heartbeat` is provided and
a fetch's `expires` is under 10 seconds, the fetch sends no heartbeat. A read option that
is zero or negative, a no-wait fetch with an `expires`, and a fetch given neither a batch
nor a byte limit are an error before the client sends the request. A fetch sends the
batch, byte limit and `expires` it is given, and a provided `idle_heartbeat`, unchanged,
except where this section or Recovery says otherwise. A read option that is not given gets
its default from this section in a fetch, and from ADR-37's consume in a continuous read;
a no-wait of `false` counts as not given. The client may itself report an `idle_heartbeat`
over half the `expires` as an error before it sends any pull request.

Fetches do not create their own consumer; each fetch uses the current consumer. A fetch
sends its batch and byte limit as the pull request's `batch` and `max_bytes`, and with
only a byte limit it sends a batch of 1,000,000. It ends when its batch or byte limit is
met, it expires, a gap ends it, the recreation attempts are used up, or the server ends
its pull request with a status that is not a reason to recreate, such as a `409` status
with description `Message Size Exceeds MaxBytes`. A status ADR-37 lists as an error, other
than a reason to recreate, is reported to the application; for example, the server answers
a `400` status to a pull request whose `idle_heartbeat` is over half its `expires`. A
fetch expires when the server ends its pull request with a `408` status or, if none
arrives, on the client's own timer shortly after its `expires`. Every stream message
received for a pull request counts toward its limits, also one the client dropped or
reported as an error, but not one that arrives on an old consumer's subject, and a limit
is met once the count or the bytes reach it. A message counts toward a byte limit with its
size as ADR-37 calculates it. When the server ends a continuous read's pull request with a
status that is not a reason to recreate, the client handles it as ADR-37's consume does.

### Sequence tracking

The last stream sequence and last consumer sequence are those of the last message the
client accepted for delivery to the application, and 0 before any message. The next
expected consumer sequence is the last consumer sequence plus 1. The client drops any
message from a consumer other than the current one, which it tells by the consumer name in
the message's reply subject, read in the JetStream ack subject format ADR-37 defines; such
a message is never a gap. It accepts a message from the current consumer only when its
consumer sequence is the next expected one. The stream sequence is not checked: it can
jump ahead, for example with a filter, after messages were deleted, or at a new consumer's
first message, and that is not a gap.

A message without a status header whose reply subject is not in that format is reported to
the application as an error instead of handed to it, and the read continues; it still
starts the heartbeat interval again, changes no sequence and causes no recreation.

### Heartbeats and flow control

The client handles heartbeats and flow control messages itself and never hands them to the
application. Each consumer gets its own deliver subject, or in pull mode its own inbox,
and every message belongs to the consumer whose subject it arrives on. A message that
arrives on an old consumer's subject is dropped, whatever its reply subject; it does not
start the heartbeat interval again and does not count toward a fetch's limits.

Heartbeats are missed when neither a message nor a heartbeat arrives within twice the
`idle_heartbeat` interval. The interval starts when a consumer is created, when a pull
request is sent and when the client reconnects, and starts again whenever any message for
the current consumer arrives: a stream message, a heartbeat, a flow control message or a
status message. The client does not check for missed heartbeats while it is not connected,
while it recreates the consumer, for a pull request that carries no positive
`idle_heartbeat`, or in a fetch while no pull request is outstanding. A pull request is
outstanding from when it is sent until its batch or byte limit is met, its fetch ends, or
the server ends it with any status other than a `100` idle heartbeat, such as the `408`
status that marks its expiry. A continuous read checks for as long as it runs: from its
start until it stops.

In push mode and for a continuous read, the client hands messages to the application in
one or more of three ways, and every rule holds for each way it offers: a callback called
for each message, an iterator whose call returns the next message, or a channel, a queue
the application holds and takes messages from itself. A message counts as handed to the
application once the callback for it returns, once an iterator call returns it, or once
the client has put it in the channel, and a message the client dropped or reported as an
error counts as handed too.

In push mode the client replies with an empty message to the reply subject of a flow
control message once every message before it has been handed to the application, and to
the subject in a heartbeat's `Nats-Consumer-Stalled` header as soon as the heartbeat
arrives. It sends neither reply for an old consumer.

### Recovery

The client recreates the consumer when:

- a message arrives whose consumer sequence is not the next expected one
- a heartbeat arrives whose `Nats-Last-Consumer` header is equal to or greater than the
  next expected consumer sequence
- heartbeats are missed
- the server reports that the consumer was deleted, with a `409` status and description
  `Consumer Deleted`
- a pull request gets no responders

The first two are a gap. A heartbeat without a `Nats-Last-Consumer` header, or whose value
is not a number made of ASCII digits only that fits in an unsigned 64-bit integer, is not
a gap. While the client recreates the consumer, it ignores any further reason to recreate
until it accepts a successful create reply for the new consumer or the recreation stops
because its attempts are used up or its fetch ends.

To recreate the consumer, the client:

1. Stops reading from the current consumer: in push mode it unsubscribes the old deliver
   subject, and in pull mode it sends no more pull requests to it. The application's
   subscription or read continues.
2. Should send a request to delete the consumer it replaces, and does not wait for the
   reply; a client that sends none leaves that consumer for the server to remove once its
   inactive threshold passes. A client that sends it may send it again, for example when
   it retries the create or after a reconnect; a repeat names that same consumer and is
   sent only until the client accepts a successful create reply for the new consumer or
   the recreation stops. When the next fetch starts a stopped recreation again, the same
   holds for that recreation: the client may send the delete and repeat it until it
   accepts a successful create reply or the recreation stops again. The delete does not
   have to be sent before the create.
3. Sets the last consumer sequence back to 0 and keeps the last stream sequence.
4. Creates the next `<prefix>_<n>` consumer with the same settings, starting:
    - after a message was accepted, with `deliver_policy: by_start_sequence`,
      `opt_start_seq` the last stream sequence plus 1, and no `opt_start_time`;
    - before any message was accepted, where the user asked the first consumer to start.

When creating a new consumer during recovery fails for any reason, no responders included,
the client tries again with the same name. Each attempt has a timeout the client chooses,
no shorter than its JetStream API request timeout, such as 10 seconds; an attempt without
a reply within it has failed, and a later reply is ignored. The client waits before each
retry. The first wait is about 1 second, and the wait grows up to a cap of a few seconds
the client chooses, for example doubling up to 10 seconds; it goes back to its first value
for each recreation. The maximum recreation attempts counts every attempt of one
recreation, the first included. When they are used up, the client reports the error to the
application and stops the read, except that a fetch returns the messages accepted so far,
then the error, and only that fetch ends. Besides that, the read reports nothing about
recovery. Whether the client also tells the application about recovery by other means,
such as an error callback, is up to the client.

While the client is not connected, it neither starts nor continues a recreation; once it
reconnects, it acts on a reason to recreate that arrived before the disconnect and resumes
a recreation under way. How it times and counts attempts around a disconnect is up to the
client.

A gap ends a fetch with the messages accepted before it; the old consumer stays the
current one until the next fetch starts and recreates the consumer before its pull
request. For any other reason to recreate, the fetch continues with the new consumer, with
what is left of its batch, byte limit and expiry. A fetch's expiry runs from its start and
keeps running while it waits for a new consumer, also while the client is not connected. A
fetch that expires before the client accepts a successful create reply for the new
consumer, or has less than 1 second left once it does, ends with the messages accepted so
far. When a fetch ends before then, the recreation stops with it and a create reply after
that is ignored; the next fetch starts it again with the same name before its pull
request, with its attempts and waits counted afresh. A fetch that creates the consumer
before its pull request, after a gap or to restart a recreation, sends its whole batch and
byte limit and what is left of its expiry. A pull request that carries what is left of a
fetch's expiry carries no `idle_heartbeat` when the heartbeat is over half of that.

The client may let the application read the consumer info. Reading it returns the info of
the last consumer whose create reply the client accepted, also while it recreates: the
info it kept, or the server's answer for that consumer, which is an error once the server
no longer has it.

## Consequences

- Messages are not acknowledged and not redelivered. The client recovers a lost message by
  reading it again from the stream. When the stream no longer holds it, the application is
  not told that it was skipped.
- The consumer is a single replica held in memory, so it costs the server little, and it
  is lost when its server restarts. The client then recreates it.
- A consumer recreated before any message was accepted starts where the first one was
  asked to start. With a `deliver_policy` of `new` or `last`, messages published in
  between can be skipped.
- After a recreation, a `deliver_policy` of `last_per_subject` delivers every later
  message, not only the last one per subject.
