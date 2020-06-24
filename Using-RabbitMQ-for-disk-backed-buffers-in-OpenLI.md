###  Enabling RabbitMQ to create a resilient link between the collectors and mediators.
This is a feature added in OpenLI 1.0.6.

Using RabbitMQs persistent link, acknowledgement and heart-beating features, OpenLI is able to weather connection loss between the mediator and collector.
To enable this feature RabbitMQ must be installed and accessible from `localhost` on each collector device.


### RabbitMQ Server Setup
If using SSL Authentication for the Mediator/RabbitMQ login, the SSL Auth plugin needs to be enabled before starting the RabbitMQ server.
```
rabbitmq-plugins enable rabbitmq_auth_mechanism_ssl
```

The RabbitMQ instance needs to have an `OpenLI` `vhost`.
Accounts need to be created for the OpenLI components to login with, including username/password and permissions.
The username and password do not have to be unique for each component that is connecting.

However, if you intend to use SSL Auth then the account name must be the common name of the certificate the mediator is using. The password is not used by OpenLI when SSL Auth is enabled, but is still required by RabbitMQ.
```
rabbitmqctl add_vhost "OpenLI"
rabbitmqctl add_user "username" "password"
rabbitmqctl set_permissions -p "OpenLI" "username" ".*" ".*" ".*"
```
### Mediator Config
To enable receiving messages from a RabbitMQ instance, the mediator must set the `RMQenabled` option to true.
The config file for the mediator must also contain the username/password to login, the frequency to send heartbeats to RMQ and a flag to indicate whether SSL Auth should be used to connect to the RabbitMQ server. If SSL Auth is enabled then the certificates will be the same ones used for other OpenLI TLS operations.

For example:
```
RMQname: username		#username to login
RMQpass: password		#password to login (Only needed if not using SSL Auth)
RMQheartbeatfreq: 30	        #time between Heartbeats (2x this is the timeout for detecting a dropped connection)
RMQenabled: true		#Set to true to enable RMQ
RMQSSL: false		        #Set to true to enable SSL Auth

tlscert: /etc/openli/openli-mediator-crt.pem
tlskey: /etc/openli/openli-mediator-key.pem
tlsca: /etc/openli/openli-ca-crt.pem
```
If `RMQheartbeatfreq` is not supplied or set to 0, then heartbeats will be disabled. This will mean connection loss to the RabbitMQ server will not be detected until the death of the TCP connection. Unacknowledged messages will still persist on the RabbitMQ server however.

### Collector Config
The config file for each Collector needs to contain the RabbitMQ login information for the local RabbitMQ instance.
```
RMQenabled: true
RMQname: "username"
RMQpass: "password"
```

### Other options
By default, an OpenLI mediator will assume that a collector's RabbitMQ instance is listening on port 5671 and the IP address that the collector itself connects to the mediator from.

If you need to override the port number (e.g. because you've configured RabbitMQ to listen on a different port), you may add the `RMQport` config option to both the collector and mediator configuration files.
```
RMQport: 15671      # connect to RabbitMQ on port 15671 instead of 5671
```
