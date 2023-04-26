There is now an officially-supported graphical user interface for managing intercept configuration on the OpenLI provisioner.

The UI is a simple web application that allows you to configure OpenLI intercepts from within your web browser.

The UI code is open source (GPLv3 license) and you can build upon it to create your own custom application, if desired. The source code is available at https://github.com/OpenLI-NZ/openli-provisioner-web.

## Installation

The UI web service requires a web server to run. All install instructions assume that you are going to use the `apache2` web server, but it would not be difficult to port the included apache config over to a different server (e.g. nginx) if that is what you would prefer.

The UI web service does not need to be installed on the same host as the OpenLI provisioner, but it may make sense for you to do that.

### Installing via Debian Package
NOTE: the package will install apache2 as a dependency. If you want to use a different web server, you should do a "manual" install.

```
sudo apt-get install apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/wand/openli/cfg/setup/bash.deb.sh' | sudo -E bash
sudo apt-get update

sudo apt install openli-provisioner-web
```

### Installing via RPM
NOTE: the package will install httpd (aka apache) as a dependency. If you want to use a different web server, you should do a "manual" install.

```
curl -1sLf 'https://dl.cloudsmith.io/public/wand/openli/cfg/setup/bash.rpm.sh' | sudo -E bash
yum install openli-provisioner-web
```

### Manual install
A manual install is recommended if you intend to use a web server other than apache or are using a Linux distribution that does not support .deb or .rpm packages.

Before beginning a manual install, please make sure that the following software is installed:
 * apache2 (or some equivalent web server)
 * redis
 * python3 virtual environments
 * systemd / systemctl
 * curl
 * make

On a Debian / Ubuntu system, these prerequisites can be installed by running:
```
sudo apt install -y apache2 redis-server python3-venv systemctl curl make
```

For RHEL and its derivatives, instead run:
```
sudo yum install -y httpd make redis systemd curl make mod_ssl findutils
```
Note that `httpd` is the rpm for the apache2 server.

Once you have the prerequisites, you can install the OpenLI provisioner web UI by running:

```
git clone https://github.com/OpenLI-NZ/openli-provisioner-web.git
cd openli-provisioner-web
sudo ./scripts/openli-web-provisioner-install-manual.sh
```

## Configuration

There are 3 configuration files that are used by the provisioner UI which you will need to edit before starting the UI service.

### Core configuration

`/etc/openli-provisioner-web/config.yml`

This is a YAML configuration file that contains core configuration for the UI service itself.

The config options included in this file are:
 * `api_url` -- set this to the URI where your OpenLI provisioner is listening for REST API requests. If your provisioner is using TLS, make sure that your URI begins with `https://`.
 * `api_auth_enabled` -- set this to true if the OpenLI provisioner REST API is configured to require authentication (either via digest auth or API key), otherwise set this to false.
 * `ignore_tls_verification` -- set this to true if the OpenLI provisioner is using a self-signed certificate for TLS, otherwise set this to false.
 * `log_level` -- defines how much logging that the UI service should do. Should be one of [ `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`] in decreasing order of verbosity -- `INFO` or `WARN` are good choices if you have no strong preference otherwise.
 * `redis_host` -- the host that is providing the redis service for the UI. Usually this will be `localhost`.
 * `redis_port` -- the port that the redis service is listening on for connections. Usually this will be `6379` unless you have modified your redis configuration.
 * `redis_db` -- the ID of the redis database to use for the UI service. Unless you have a good reason otherwise, `0` is the correct value to use here.
 * `session_cookie_path` -- the location where the browser will store the cookies for the UI service. `/` is fine to use here, but you may put a more specific path if you prefer.
 * `session_cookie_secure` -- if set to true, session cookies will always be encrypted when sent to and from the browser.
 * `session_cookie_domain` -- the domain to associate with the session cookies -- this should match the domain where you are going to host the provisioner UI site (e.g. if you will be hosting the UI at `https://foo.example.org`, then set this option to `foo.example.org`).
 * `session_cookie_signing_key` -- the key to use when signing the session cookies -- ideally this should be a long (32 chars +) string of random characters.

### GUnicorn configuration

`/etc/openli-provisioner-web/gunicorn.py`

This is the configuration for the GUnicorn WSGI service that runs the UI service backend. The config is expressed as simple Python code.

The only configuration option in this file that you typically need to worry about is the `bind` option, which should be set to the address and port that you want the UI itself to be reachable on. `0.0.0.0` is a valid address if you want to listen on all interfaces, but it probably makes most sense to limit the UI to only be reachable on a specific address.


### Apache config
`/etc/apache2/sites-available/openli-provisioner-web.conf` for Debian/Ubuntu .deb installs

`/etc/httpd/conf.d/openli-provisioner-web.conf` for .rpm installs

