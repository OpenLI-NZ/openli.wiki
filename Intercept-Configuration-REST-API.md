This page documents the REST-like API that can be used to add, modify or remove active interceptions within a running instance of OpenLI.

**Note that the REST API is still under active development and may be subject to change**

### Intercept Configuration Service
By default, the OpenLI provisioner will listen on TCP port 8992 on all interfaces for requests against the REST API. You can change this by setting the `updateaddr` and `updateport` configuration options in the provisioner configuration file. See [the Provisioner documentation](https://github.com/wanduow/openli/blob/master/doc/ProvisionerDoc.md) for more details.

The service itself is implemented using [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/).

### Using POST to add configuration

### Using DELETE to remove configuration

### Using PUT to modify configuration

### Using GET to browse configuration