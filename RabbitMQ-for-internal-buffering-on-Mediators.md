This page describes how to configure RabbitMQ to act as an internal message broker for the OpenLI mediator.

This is a mandatory feature that was added in version 1.1.0.

This is not to be confused with the optional capability where RabbitMQ may also be used to create resilient message pipelines between OpenLI collectors and mediators. This feature is described on a [[separate page | Using-RabbitMQ-for-buffering-on-the-Collector ]].

### Introduction

In OpenLI version 1.1.0, RabbitMQ server became a mandatory dependency for the OpenLI mediator. This is because the mediator code underwent a serious restructure to enable more parallelism for performance reasons and we now required a message broker to a) ensure that intercept records being received by one particular thread are then able to make their way to the correct destination (which was almost always via another thread), and b) to resolve some problems in previous OpenLI versions where intercept records that had been received by the mediator but not successfully forwarded on to the rightful LEA could be "lost" if the mediator was restarted.

Rather than re-invent the wheel ourselves, it made the most sense to employ an existing message brokering system to do the job for us. Since we already had some experience with RabbitMQ from our earlier implementation of buffering on the collectors, RabbitMQ was the obvious choice.

### Notes for Packaged Install users

If you've installed the OpenLI mediator for version 1.1.0 or later using our pre-built binary packages (.deb or .rpm), the RabbitMQ server on your mediator will be automatically configured for you and you should not need to do any additional manual configuration to make your mediator function correctly.

### For Manual Installs

If you've installed your OpenLI mediator manually, then you will also need to configure the RabbitMQ instance yourself to allow the mediator to pass messages internally.

First, if you haven't already done so, install RabbitMQ server. Instructions can be found at <https://www.rabbitmq.com/download.html>

Configure RabbitMQ on your mediator to only accept connections from localhost by adding the following lines to a config file called `/etc/rabbitmq/rabbitmq.conf` (note, if this file does not exist then just create it -- if it does exist, just add the config to it):

```
listeners.tcp.default = 127.0.0.1:5672
loopback_users.guest = false
```

Start the RabbitMQ service:
```
service rabbitmq-server restart
```

**NOTE: it is VERY important that you name your vhost and user exactly as described in these instructions.**
Using other names will cause your OpenLI mediator to fail to authenticate with RabbitMQ.

Next, create the `OpenLI-med` vhost on your RabbitMQ server:
```
rabbitmqctl add_vhost "OpenLI-med"
```

Create the `openli.nz` user and assign them a password:
```
rabbitmqctl add_user "openli.nz" "<secretpassword>"
```

**NOTE: due to a bug in the RabbitMQ C libraries, your password must not contain the `$` character.**
I'd also recommend avoiding other characters that have a "special" meaning in regular expressions (`^`, `?`, `*`, `+`, `[`, `]`, etc).

Give the new user permissions to interact with the `OpenLI-med` vhost:
```
rabbitmqctl set_permissions -p "OpenLI-med" "openli.nz" ".*" ".*" ".*"
```

The last thing you need to do is to provide your OpenLI mediator with the password for the `openli.nz` user. There are two ways you can do this. The first is by adding a configuration option to your mediator config file (e.g. `/etc/openli/mediator-config.yaml`) as shown below:
```
RMQlocalpass: <secretpassword>
```

The second is to create a file at `/etc/openli/rmqinternalpass` that contains ONLY the password that the mediator should use for internal RabbitMQ interactions. Make sure that the file is only readable by the user that is going to be running the OpenLI mediator process.

Note that if you provide the password using both methods, the one in the mediator config file has precedence over the one provided in `/etc/openli/rmqinternalpass`.


### Validation

You can check if the mediator password has been configured correctly by starting the mediator and checking the logs. If your mediator is reporting messages like:

```
OpenLI Mediator: failed to log into RMQ broker using plain auth in agency thread pcapdisk
```

then your mediator is almost certainly trying to use an incorrect password to access the internal RabbitMQ queues. You will need to fix this for your mediator to function.

Note that if all else fails, you should be able to reset the `openli.nz` user password by running:
```
rabbitmqctl change_password "openli.nz" "<anewpassword>"
```

### Removing RabbitMQ

If, for some reason, you decide that you do not want to run an OpenLI mediator on a particular host any more then you may also want to remove the RabbitMQ server configuration from that host.

If you installed your OpenLI mediator using a package, then simply removing the package will also remove the associated RabbitMQ config (note that the `--purge` option will be required when removing a `.deb` package).

If you installed your mediator manually, you can remove the RabbitMQ configuration with the following commands:
```
rabbitmqctl delete_user "openli.nz"
rabbitmqctl delete_vhost "OpenLI-med"
```

You may also want to delete `/etc/openli/rmqinternalpass` if you created that file.