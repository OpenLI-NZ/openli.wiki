###  Enabling RabbitMQ to create a resilient link between the Collectors and Mediators.
This is a feature added in OpenLI-1.0.6.

Using RMQs persistent link, acknowledgement and heart-beating features, OpenLI is able to weather connection loss between the mediator and collector.
To enable this feature RMQ must be installed and accessible from `localhost` on each Collectors machine.


### RabbitMQ Server Setup
If using SSL Auth for the Mediator/RMQ login, the SSL Auth plugin needs to be enabled before starting the RMQ server.
```
rabbitmq-plugins enable rabbitmq_auth_mechanism_ssl
```

The RMQ instance needs to have an `OpenLI` `vhost`.
Accounts need to be created for the OpenLI components to login with, including username/password and permissions.
They do not have to be unique for each Collector and Mediator connecting, but if using SSL Auth the account name will be the common name of the certificate the mediator is using, the password is not used by OpenLI, but still usable to RMQ.
```
rabbitmqctl add_vhost "OpenLI"
rabbitmqctl add_user "username" "password"
rabbitmqctl set_permissions -p "OpenLI" "username" ".*" ".*" ".*"
```
### Mediator Config
The config file for the Mediator needs to contain the username/password to login, confirmation that RMQ is enabled, SSL enable, and the time between heartbeats to RMQ.
If SSL is used the certificates are the same ones used by TLS.
```
RMQname: username		#username to login
RMQpass: password		#password to login (Only needed if not using SSL Auth)
RMQheartbeatfreq: 30	#time between Heartbeats (2x this is the timeout for detecting a dropped connection)
RMQenabled: true		#Set to true to enable RMQ
RMQSSL: false		#Set to true to enable SSL Auth

tlscert: /etc/openli/openli-mediator-crt.pem
tlskey: /etc/openli/openli-mediator-key.pem
tlsca: /etc/openli/openli-ca-crt.pem
```
If `RMQheartbeatfreq` is not supplied or set to 0, then heartbeats will be disabled, this will mean the connection loss will not be detected until the death of the TCP connection, unacknowledged messages will still be persisted on the RMQ side however.

### Collector Config
The config file for each Collector needs to contain the login information for that instance.
```
RMQname: "username"
RMQpass: "password"
```

