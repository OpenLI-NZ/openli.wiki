This page documents the REST-like API that can be used to view or modify the configuration for your OpenLI collectors.

This API is in addition to the [intercept configuration REST API](https://github.com/OpenLI-NZ/openli/wiki/Intercept-Configuration-REST-API), which you can use to manage the active intercepts for your OpenLI instance.

It is possible to configure the REST API to require user authentication via either Digest-Auth or an API key. See [the REST API authentication wiki page](https://github.com/wanduow/openli/wiki/Authenticated-REST-API) for more details on how to enable this feature.

### The REST API service

By default, the OpenLI provisioner will listen on TCP port 8992 on all interfaces for requests against the REST APIs. You can change this by setting the `updateaddr` and `updateport` configuration options in the provisioner configuration file. See [the Provisioner documentation](https://github.com/wanduow/openli/blob/master/doc/ProvisionerDoc.md) for more details.

The service itself is implemented using [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/).

Collector configuration is stored in a file on disk on the collector itself. This file is updated after each REST API call has completed. Manual edits to this file will not take effect unless the collector is restarted (or receives a SIGHUP).

Security and access control for the REST API socket is the responsibility of the OpenLI user. While OpenLI includes support for user authentication using either Digest-Auth or an API key, we strongly recommend the use of additional access controls to prevent unwanted hosts from making connections to the REST API socket.

### Supported requests

```
GET collectors/
```

Use this method to fetch the current configuration for all collectors that the OpenLI provisioner is aware of.

The collector object contains the following fields:
* `name` -- the UUID for the collector
* `ipaddress` -- the IP address of the collector (from the provisioner's perspective)
* `configuration` -- A JSON object containing the current collector configuration
* `firstseen` -- the Unix timestamp when the collector first connected to the provisioner
* `lastseen` -- the Unix timestamp when the collector last reported to the provisioner
* `x2x3listeners` -- the set of X2/X3 ingestion sockets that have been configured on the collector, including ones that have been disabled.
* `udpsinks` -- the set of UDP Sink sockets that have been configured on the collector, including ones that have been disabled

---

```
PUT collectors/
```

Use this method to change individual settings in the configuration for a collector.

The object included in the request body must take the following format:
```
{ "name": <UUID>, "configuration": { <KEY>: <NEW VALUE> } }
```

`<UUID>` must match the UUID of an existing collector whose configuration you want to modify.
`<KEY>` must be one of the following:

| key | value type | supported version | required role | restart required | notes |
| --- | ---------- | ----------------- | ------------- | ---------------- | ----- |
| `sipallowfromident` | boolean | 1.1.17 | `system`| No | If true, the "From:" field in SIP INVITEs may be used as the identity of the caller |
| `sipignoresdpo` | boolean | 1.1.17 | `system` | No | If true, do not use the `o=` fields in SDP to determine if two Call-Ids are legs from the same call |
| `sipdebugfile` | string | 1.1.17 | `system` | No | The directory on disk to write pcaps that contain abnormal SIP traffic to assist with debugging |
| `sipdisableredirect` | boolean | 1.1.17 | `system` | No | If true, SIP worker threads will not send copies of packets that cannot be matched to an existing call with other worker threads |
| `sipusesessiondir` | boolean | 1.1.20 | `system` | No | If true, include a SessionDirection field in IRIs generated from SIP calls to indicate who initiated the call |
| `sipignoresessionid` | boolean | 1.1.20 | `system` | No | If true, RFC 7329 Session Identifiers are not used to determine if two Call-Ids are legs from the same call |
| `operatorid` | string | 1.1.20 | `system` | No | The default Operator Identifier to use for all intercepts by this collector, if no specific Operator Identifier is configured for an intercept |
| `networkelementid` | string | 1.1.20 | `system` | No | The Network Element Identifier for this collector. Should describe the location within your network where the collector is located. |
| `interceptpointid` | string | 1.1.20 | `system` | No | The Interception Point Identifier for this collector. Optional, used to differentiate between multiple collector instances that share the same Network Element Identifier. |
| `RMQenabled` | boolean | 1.1.24 | `system` | No | If true, intercept records will be pushed to a local RabbitMQ server for forwarding to their respective mediator. If false, the records will be sent directly to the mediator using a TCP stream. |
| `tlsgroups` | string | 1.1.24 | `system` | No | The set of TLS groups that should be supported by this collector when accepting SSL connections. If not set or set to an empty string, the collector will use OpenSSL's default groups. |
| `etsitls` | boolean | 1.1.24 | `admin` | No | If true, TCP sessions between this collector and the mediator(s) will use TLS. Note that the `etsitls` configuration option on the mediator(s) must match the configuration of the collector, otherwise they will refuse to talk to one another. To enable this option, you must also have configured TLS certificates and keys in the collector config YAML file. |
| `seqtrackerthreads` | integer | 1.1.24 | `admin` | Yes | The number of worker threads to spawn for tracking sequence numbering for intercepted sessions / calls (minimum is 1) |
| `encoderthreads` | integer | 1.1.24 | `admin` | Yes | The number of worker threads to spawn for encoding intercept records to match the ETSI 102 232 ASN.1 format (minimum is 1). |
| `forwardingthreads` | integer | 1.1.24 | `admin` | Yes | The number of worker threads to spawn for forwarding encoded intercept records to the mediator(s), either via TCP or RabbitMQ (minimum is 1) |
| `sipthreads` | integer | 1.1.24 | `admin` | Yes | The number of worker threads to spawn for parsing SIP messages and tracking SIP call state for intercept targets (minimum is 1). |
| `emailthreads` | integer | 1.1.24 | `admin` | Yes | The number of worker threads to spawn for parsing SMTP, IMAP and POP3 messages and tracking mail client session state for intercept targets (minimum is 0). |
| `gtpthreads` | integer | 1.1.24 | `admin` | Yes | The number of worker threads to spawn for parsing GTP messages and tracking GTP tunnel state for mobile intercept targets (minimum is 0). |
| `sctpthreads` | integer | 1.1.24 | `admin` | Yes | The number of worker threads to spawn for parsing packets using SCTP and identify SIGTRAN containing communications for mobile intercept targets (minimum is 0). | 
| `maskimapcreds` | boolean | 1.1.24 | `system` | No | If true, plain text or base64 encoded credentials within intercepted IMAP messages will be obscured. Only applies to email intercepts, not IP intercepts. |
| `maskpop3creds` | boolean | 1.1.24 | `system` | No | If true, plain text or base64 encoded credentials within intercepted POP3 messages will be obscured. Only applies to email intercepts, not IP intercepts. |
| `allowimapidoverrides` | boolean | 1.1.24 | `system` | No | If true, allow fields in IMAP ID commands to override the IP addresses and ports for an IMAP session (i.e. to inject the "real" server and client addresses/ports into the intercept record). |
| `delayedimaploginiri` | boolean | 1.1.24 | `system` | No | If true, wait for a possible ID command after authentication before emitting a login IRI for IMAP sessions (i.e. to override client/server addresses and ports). If false, a login IRI will be generated as soon as authentication completes |
| `defaultemaildomain` | string | 1.1.24 | `system` | No | When performing email interception, usernames that do not explicitly include a domain in their login username will have this domain appended to construct their full email address. |
| `emailforwardingheaders` | array of strings | 1.1.24 | `system` | No | A list of additional headers within the SMTP message body to check for the target's email address to support interception of automatically forwarded emails by the target (i.e. where the target will not appear in either the `MAIL FROM` or `RCPT TO` commands). |
| `emailsessiontimeouts` | key-value pairs | 1.1.24 | `system` | No | The number of minutes that an email session must be inactive before the collector will expire it. Each mail protocol's timeout is specified separately using a key-value pair (e.g. `{"smtp": 15, "pop3": 20, "imap": 5}` |
| `inputs` | array of objects | 1.1.24 | `admin` | Just the affected capture interfaces | Sets the configuration for existing packet capture inputs. Can only be used to modify configuration for existing inputs and each submitted object must include a `uri` field that matches the URI of the input that is being modified. A table with supported configuration options for an input is provided below. |


**Supported configuration options for "inputs"**
| key | value type | supported version | restart required | notes |
| --- | ---------- | ----------------- | ---------------- | ----- |
| `uri` | string | 1.1.24 | No | Must match the input that you want to modify |
| `threads` | integer | 1.1.24 | Yes | The number of packet processing threads used by this capture input |
| `hasher` | string | 1.1.24 | Yes | The hashing method to use to distribute packets to processing threads. Allowed values are `radius`, `bidirectional`, or `balanced` |
| `filter` | string | 1.1.24 | Yes | A BPF expression. Only packets matching this BPF expression will be captured and parsed by the collector. |
| `stripvxlan` | integer | 1.1.24 | Yes | UDP packets with this destination port will be assumed to be encapsulated by VXLAN and those headers will be stripped accordingly before applying any interception logic. Set to 0 to disable VXLAN stripping. |
| `reportdrops` | boolean | 1.1.24 | No | If true, the OpenLI collector will log a message whenever it detects packet drops on this capture interface. |

Note: support for more configuration options will be added to future versions of OpenLI.

Note: attempts to modify the configuration of a collector that is not currently in contact with the provisioner will be rejected.

Note: roles are introduced in OpenLI 1.1.24; earlier versions allow authenticated REST API users to modify any supported parameter.

Note: any user with the `admin` role automatically also has the `system` role. 

Note: when setting a configuration options that requires a restart to apply, the collector will attempt to automatically restart as soon as the configuration change is committed to its local YAML config file. It is **strongly** recommended that you do NOT adjust these settings while you have an active intercept running.

Within `configuration`, there is also information about the status of the TCP connections to each mediator that the collector is aware of, which can be found under the `mediator_dests` key. If RabbitMQ is being used to forward intercept records to mediators, the status of each forwarding thread's connection to the RabbitMQ service can also be found under the key `RMQforwarders`. 

---

```
POST x2x3listener/
```

This method can be used to add a new X2X3 listening socket on to an active collector. Note that new X2X3 sockets that are configured for a collector that is not currently active will not be applied, even if the collector becomes active later on.

The object included in the request body should take the following format, where `<uuid>` must be the UUID of the collector that you want to add the X2X3 listener to:

```
{ "uuid": <uuid>, "ipaddress": <listen address>, "port": <listen port> }
```

---

```
POST udpsink/
```

This method can be used to add a new UDP sink to an active collector. Note that new UDP sinks that are configured for a collector that is not currently active will not be applied, even if the collector becomes active later on.

This method was added in OpenLI 1.1.20.

The object included in the request body should take the following format, where `<uuid>` must be the UUID of the collector that you want to add the UDP sink to:

```
{ "uuid": <uuid>, "ipaddress": <listen address>, "port": <listen port> }
```

---

```
POST vendormirror/
```

This method can be used to add a new "alumirror", "jmirror", or "ciscomirror" to an active collector. Note that new vendor mirrors that are configured for a collector that is currently inactive will not be applied, even if the collector returns later on.

This method was added in OpenLI 1.1.24.

The object included in the request body should take the following format, where `<uuid>` must be the UUID of the collector that you want to add the vendor mirror to:

```
{ "uuid": <uuid>, "ipaddress": <the mirror receiver address>, "port": <the mirror receiver port>, "type": <vendor type> }
```

The value of the `type` field must be one of the following values: `alumirror`, `jmirror`, `ciscomirror`.


---

```
DELETE x2x3listener/<uuid>,<ipaddress>,<port>
```

This method may be used to remove an X2X3 listening socket from an active collector. Note that any removals that are attempted for a collector that is not currently active will not be applied, even if the collector becomes active later on.

You must include the UUID of the collector, as well as the IP address and port of the particular socket you wish to disable, in the URL path that you send your `DELETE` request to. The parameters must be provided in the correct order, and must be separated by comma (`,`) characters.

---

```
DELETE udpsink/<uuid>,<ipaddress>,<port>
```

This method may be used to remove a UDP sink from an active collector. Note that any removals that are attempted for a collector that is not currently active will not be applied, even if the collector becomes active later on.

This method was added in OpenLI 1.1.20.

You must include the UUID of the collector, as well as the IP address and port of the particular sink that you wish to disable, in the URL path that you send your `DELETE` request to. The parameters must be provided in the correct order, and must be separated by comma (`,`) characters.

---

```
DELETE vendormirror/<uuid>,<type>,<ipaddress>,<port>
```

This method may be used to remove a vendor mirror from an active collector. Note that any removals that are attempted for a collector that is not currently active will not be applied, even if the collector becomes active later on.

This method was added in OpenLI 1.1.24.

You must include the UUID of the collector, as well as the vendor type, IP address and port of the particular mirror that you wish to disable, in the URL path that you send your `DELETE` request to. The parameters must be provided in the correct order, and must be separated by comma (`,`) characters.