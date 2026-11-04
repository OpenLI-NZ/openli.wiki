This page documents the REST-like API that can be used to view or modify the configuration for your OpenLI mediators.

This API is in addition to the [intercept configuration REST API](https://github.com/OpenLI-NZ/openli/wiki/Intercept-Configuration-REST-API), which you can use to manage the active intercepts for your OpenLI instance, and the [collector configuration REST API](https://github.com/OpenLI-NZ/openli/wiki/Collector-Configuration-REST-API), which you can use to modify the configuration of your OpenLI collectors.

It is possible to configure the REST API to require user authentication via either Digest-Auth or an API key. See [the REST API authentication wiki page](https://github.com/wanduow/openli/wiki/Authenticated-REST-API) for more details on how to enable this feature.

### The REST API service

By default, the OpenLI provisioner will listen on TCP port 8992 on all interfaces for requests against the REST APIs. You can change this by setting the `updateaddr` and `updateport` configuration options in the provisioner configuration file. See [the Provisioner documentation](https://github.com/wanduow/openli/blob/master/doc/ProvisionerDoc.md) for more details.

The service itself is implemented using [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/).

Mediator configuration is stored in a file on disk on the mediator itself. This file is updated after each REST API call has completed. Manual edits to this file will not take effect unless the mediator is restarted (or receives a SIGHUP).

Security and access control for the REST API socket is the responsibility of the OpenLI user. While OpenLI includes support for user authentication using either Digest-Auth or an API key, we strongly recommend the use of additional access controls to prevent unwanted hosts from making connections to the REST API socket.

### Supported requests

```
GET mediators/
```

Use this method to fetch the current configuration for all mediators that the OpenLI provisioner is aware of.

The mediator object contains the following fields:
* `mediatorid` -- the ID for the mediator
* `ipaddress` -- the IP address of the mediator (from the provisioner's perspective)
* `configuration` -- A JSON object containing the current mediator configuration and the status of its connections to other entities (e.g. collectors and LEA handovers).
* `firstseen` -- the Unix timestamp when the collector first connected to the provisioner
* `lastseen` -- the Unix timestamp when the collector last reported to the provisioner

Within `configuration`, there is also information about the collectors that are reporting to the mediator, such as whether they are using TCP or RabbitMQ to forward intercept records and the current state of the connection between the mediator and each of the collector's forwarding threads (and their corresponding RabbitMQ queues). This information can be found under the `collector_status` key.

Similarly, there is a key called `handover_status` that describes the current status of the handovers (both HI2 and HI3) to each agency that this mediator is aware of.

---

```
PUT mediators/
```

Use this method to change individual settings in the configuration for a mediator.

The object included in the request body must take the following format:
```
{ "name": <mediator ID>, "configuration": { <KEY>: <NEW VALUE> } }
```

`<mediator ID>` must match the ID number of an existing mediator whose configuration you want to modify.
`<KEY>` must be one of the following:

| key | value type | supported version | notes |
| --- | ---------- | ----------------- | ----- |
| `operatorid` | string | 1.1.24 | The default operator ID to put in ETSI records created by the mediator (e.g. keep alives or HI1 operations messages), if no specific operator ID has been configured for the receiving agency |
| `altoperatorid` | string | 1.1.24 | The alternative operator ID to put in ETSI records that require an operator ID that does not exceed 5 characters (e.g. certain types of HI1 operations messages). |
| `listenaddr` | string | 1.1.24 | The IP address that the mediator should listen on for incoming connections from collectors. |
| `listenport` | integer | 1.1.24 | The port number that the mediator should listen on for incoming connections from collectors. |
| `RMQheartbeatfreq` | integer | 1.1.24 | The number of seconds between each heartbeat packet that is sent to collectors that are using RabbitMQ for forwarding. Set to 0 to disable heartbeats. |
| `tlsgroups` | string | 1.1.24 | If set, will restrict TLS key exchange to only groups listed by this option value. If not set, the OpenSSL default groups are used instead |
| `etsitls` | boolean | 1.1.24 | If set to true, the TCP communication channel between this mediator and any connected collectors will use TLS. If enabled, your mediator must be configured with a usable TLS certificate and private key AND any collectors that will connect to it must also enable their corresponding `etsitls` configuration option. |
| `pcapfilename` | string | 1.1.24 | Acts as a format template for determining how any pcap trace files created by this mediator should be named. All formatting tokens supported by strftime() are supported here, as well as '%L' which will be substituted with the intercept's LIID and '%s' which will be substituted with the Unix timestamp when the file is created. If not specified, the default template is `openli_%L_%s`. You do not need to include `.pcap.gz` or `.pcap` in your template -- OpenLI will do this automatically.
| `pcapcompress` | integer | 1.1.24 | Sets the gzip compression level to use when writing pcap files. If set to 0, no compression will be applied. The largest supported compression level is 9. |
| `pcaprotatefreq` | integer | 1.1.24 | Set the maximum number of minutes between pcap trace files rotations. Rotation is aligned to the epoch. 

Note: support for more configuration options may be added to future versions of OpenLI.

Note: attempts to modify the configuration of a mediator that is not currently in contact with the provisioner will be rejected.