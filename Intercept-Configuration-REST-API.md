This page documents the REST-like API that can be used to add, modify or remove active interceptions within a running instance of OpenLI.

**Note that the REST API is still under active development and may be subject to change**

### Intercept Configuration Service
By default, the OpenLI provisioner will listen on TCP port 8992 on all interfaces for requests against the REST API. You can change this by setting the `updateaddr` and `updateport` configuration options in the provisioner configuration file. See [the Provisioner documentation](https://github.com/wanduow/openli/blob/master/doc/ProvisionerDoc.md) for more details.

The service itself is implemented using [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/).

The REST API can be used to add or modify the following provisioner configuration options:
 * IP intercepts (including UMTS / mobile intercepts)
 * VOIP intercepts
 * IP addresses and port numbers for "core" servers (such as SIP servers, RADIUS servers or GTP servers).
 * Law Enforcement Agencies
 * Default RADIUS usernames

The running intercept configuration is stored in a file on disk, which will be updated after each REST API call has completed. Note that manual edits to this file will not take effect unless the provisioner is restarted and any edits will be overwritten if the REST API is used to modify the running intercept before the provisioner is restarted.

Security and access control for the REST API socket is the responsibility of the OpenLI user. We plan to add more security features (e.g. HTTPS and authentication) eventually, but we strongly recommend the use of access controls to prevent unwanted hosts from making connections to the REST API socket.

### Using POST to add configuration

New intercept configuration may be added to the running provisioner by using an HTTP POST to send a JSON object describing the new configuration item to the appropriate URL. Depending on the item being configured (intercept vs agency vs core server), some fields in the JSON object may be optional (in which case OpenLI will set a reasonable default value), but others will be mandatory and the request will fail if those fields are missing.

| Object | URL | Field | Comment |
|--------|-----|-------|---------|
| IP intercept | http://host:port/ipintercept | "liid" | Mandatory, Key |
|              |                              | "authcc" | Mandatory |
|              |                              | "delivcc" | Mandatory |
|              |                              | "agencyid" | Mandatory |
|              |                              | "mediator" | Mandatory |
|              |                              | "vendmirrorid" | Optional |
|              |                              | "user" | Mandatory |
|              |                              | "accesstype" | Optional, defaults to "undefined" |
|              |                              | "radiusident" | Optional, defaults to no restriction |
|              |                              | "staticips" | Optional, List |

| Object | URL | Field | Comment |
|--------|-----|-------|---------|
| VOIP intercept | http://host:port/voipintercept | "liid" | Mandatory, Key |
|              |                              | "authcc" | Mandatory |
|              |                              | "delivcc" | Mandatory |
|              |                              | "agencyid" | Mandatory |
|              |                              | "mediator" | Mandatory |
|              |                              | "siptargets" | Mandatory, List |

| Object | URL | Field | Comment |
|--------|-----|-------|---------|
| Agency | http://host:port/agency | "agencyid" | Mandatory, Key |
|        |                         | "hi2address" | Mandatory |
|        |                         | "hi3address" | Mandatory |
|        |                         | "hi2port" | Mandatory |
|        |                         | "hi3port" | Mandatory |
|        |                         | "keepalivefreq" | Optional, defaults to 300 seconds |
|        |                         | "keepalivewait" | Optional, defaults to 30 seconds |

| Object | URL | Field | Comment |
|--------|-----|-------|---------|
| RADIUS Server | http://host:port/radiusserver | "ipaddress" | Mandatory |
|               |                               | "port" | Mandatory |
| SIP Server | http://host:port/sipserver | "ipaddress" | Mandatory |
|               |                               | "port" | Mandatory |
| GTP Server | http://host:port/gtpserver | "ipaddress" | Mandatory |
|               |                               | "port" | Mandatory |

### Using DELETE to remove configuration

### Using PUT to modify configuration

### Using GET to browse configuration