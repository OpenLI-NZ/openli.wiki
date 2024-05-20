## Configuring the OpenLI components
The configuration files for each component are located in `/etc/openli/`. The names of the files that the OpenLI services will attempt to read as configuration files are `provisioner-config.yaml`, `mediator-config.yaml`, and `collector-config.yaml` -- it should be fairly obvious which file is used to configure each component.

Changes to these files will not be applied unless the corresponding OpenLI service is either reloaded or restarted.

On the provisioner, the configuration containing the currently active intercepts is stored in a separate YAML file. You can choose where this file is located, but it usually makes sense to have it in `/etc/openli/` as well. You will need to make sure that the `intercept-config-file` option in your provisioner config points to this file. We strongly recommend that you use either [the REST API](Intercept-Configuration-REST-API) or the [OpenLI provisioner web interface](https://github.com/OpenLI-NZ/openli-provisioner-web) to make changes to the active intercept configuration, but you can also edit this file manually if you wish. If you edit this file yourself, you will need to either reload or restart the provisioner service to apply any changes -- changes made through the REST API or web interface do NOT require a reload, as they will be applied automatically.

You will also find some example configuration files for each component installed in the `/etc/openli` directory.

More details on the configuration file formats and the meaning of each field within can be found in the documentation installed in `/usr/share/doc/openli` or within the [`doc/`](https://github.com/wanduow/openli/tree/master/doc) directory of the source code.

## Running the OpenLI components
Each OpenLI component that you install will register itself as a service with systemd, so you can start an OpenLI component simply by running:

    sudo systemctl start openli-provisioner.service    OR
    sudo service openli-provisioner start

Old-school types who hate systemd can also invoke the init script directly (Debian / Ubuntu only):

    sudo /etc/init.d/openli-provisioner start

By default, the OpenLI component services will NOT be enabled to start on boot; however you can do this yourself fairly trivially via systemd.

## Stopping an OpenLI component
Simply repeat the command that you used to start the OpenLI service, except replace the `start` with `stop`.

## Reloading the configuration for an OpenLI component
If you've modified one of the configuration files and would like to have the running component re-load its configuration and apply any changes, simply do one of the following:

    sudo systemctl reload openli-provisioner.service    OR
    sudo service openli-provisioner reload              OR
    sudo /etc/init.d/openli-provisioner reload                          (Debian / Ubuntu only)

## Reading component logs
Each OpenLI component will write any log messages to `/var/log/syslog`.

If you use rsyslog for logging, the OpenLI packages will install a suitable rsyslog config for each component into `/etc/openli/rsyslog.d`. If you copy these over to `/etc/rsyslog.d` and restart rsyslog, OpenLI will instead write log messages into files inside `/var/log/openli`.

Logrotate is used to manage the log files so that OpenLI try to avoid filling up `/var/` over time with log messages.