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

The following tables list the URLs to POST to (replace "host" and "port" with the IP and port number configured for your update socket) and the fields that can appear in the JSON object being POSTed for each of the configuration objects that the REST API supports. More detail on the exact meaning of each of the fields can be found in the [provisioner documentation](https://github.com/wanduow/openli/blob/master/doc/ProvisionerDoc.md). Fields marked as "Key" are used to uniquely identify that object within the configuration system -- this becomes important when you wish to modify or delete the object (see PUT and DELETE sections further below).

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

Static IPs are expressed as a list of JSON objects, each containing just two fields: `iprange` and `sessionid`. `iprange` should be expressed as an IP prefix (e.g. 192.168.0.0/16). `sessionid` is the CIN that should be assigned to any intercepted traffic from that IP range. 

| Object | URL | Field | Comment |
|--------|-----|-------|---------|
| VOIP intercept | http://host:port/voipintercept | "liid" | Mandatory, Key |
|              |                              | "authcc" | Mandatory |
|              |                              | "delivcc" | Mandatory |
|              |                              | "agencyid" | Mandatory |
|              |                              | "mediator" | Mandatory |
|              |                              | "siptargets" | Mandatory, List |

SIP targets are expressed as a list of JSON objects, each containing just two fields: `username` and `realm`. `realm` is an optional field -- if not included, then the intercept applies to all SIP users with the given username, regardless of their realm.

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
| Default RADIUS Username | http://host:port/defaultradius | "username" | Mandatory |

#### Examples ####
The following examples use `curl` to POST JSON objects to an OpenLI configuration REST API listening on `10.100.100.1:9001`. Assumes that we have a running mediator (ID: 6001).

Adding a LEA called "police", with default keepalive policy:

         curl -X POST -H "Content-Type: application/json" -d '{"agencyid": "police", "hi2address": "192.168.100.1", "hi2port": "12345", "hi3address": "192.168.100.1", "hi3port": "12346"}' http://10.100.100.1:9001/agency

Adding a standard IP intercept for a target username "roger":

         curl -X POST -H "Content-Type: application/json" -d '{"liid": "EXAMPLE1", "authcc": "NZ", "delivcc": "NZ", "agencyid": "police", "mediator": "6001", "user": "roger", "accesstype": "fibre"}' http://10.100.100.1:9001/ipintercept

Adding an IP intercept for a target user called "benny", using static IPs:

         curl -X POST -H "Content-Type: application/json" -d '{"liid": "EXAMPLE2", "authcc": "NZ", "delivcc": "NZ", "agencyid": "police", "mediator": "6001", "user": "benny", "accesstype": "LAN", "staticips": [ {"iprange": "6.7.8.9/32", "sessionid": "11223"}, {"iprange": "2001:1234:5678:9abc::1/64", "sessionid": "11223"} ] }' http://10.100.100.1:9001/ipintercept

Adding a VOIP intercept for a target "steve@myrealm.com":

         curl -X POST -H "Content-Type: application/json" -d '{"liid": "EXAMPLE3", "authcc": "NZ", "delivcc": "NZ", "agencyid": "police", "mediator": "6001", "siptargets": [ {"username": "steve", "realm": "myrealm.com"} ] }' http://10.100.100.1:9001/voipintercept

Adding 192.168.250.100:5060 as a SIP server:

        curl -X POST -H "Content-Type: application/json" -d '{"ipaddress": "192.168.250.100", "port": "5060"}' http://10.100.100.1:9001/sipserver

Adding 10.250.100.1:1845 as a RADIUS server:

        curl -X POST -H "Content-Type: application/json" -d '{"ipaddress": "10.250.100.1", "port": "1845"}' http://10.100.100.1:9001/radiusserver

Adding "customer@myisp.com" as a default RADIUS username:

        curl -X POST -H "Content-Type: application/json" -d '{"username": "customer@myisp.com"}' http://10.100.100.1:9001/defaultradius
        

### Using DELETE to remove configuration

#### Intercepts and Agencies

Intercepts (both VOIP and IP) and agencies can be removed by sending an HTTP DELETE to the appropriate URL, where the URL path takes the format:

       :objecttype/:key

where `:objecttype` is one of `voipintercept | ipintercept | agency` and `:key` is the value of the "Key" field for that object type (as described in the POST section above). For intercepts, the key is the LIID. For agencies, the key is the agency ID.

For example, to remove an IP intercept which has an LIID of `EXAMPLE1`, we could do the following:

        curl -X DELETE http://10.100.100.1:9001/ipintercept/EXAMPLE1

#### Core Servers

Core servers (SIP, RADIUS, GTP) can be removed in a similar manner, but the key in this case takes on a slightly different format (note the dash between the IP and the port):

       :objecttype/:ipaddr-:port

For example, removing a SIP server on 192.168.250.100:5060:

       curl -X DELETE http://10.100.100.1:9001/sipserver/192.168.250.100-5060

#### Default RADIUS usernames

Default RADIUS usernames are also simple to remove; the key for a RADIUS username is the username itself. For example:

       curl -X DELETE http://10.100.100.1:9001/defaultradius/customer@myisp.com


### Using PUT to modify configuration

### Using GET to browse configuration