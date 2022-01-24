## OpenLI Tutorial 21: Combining RabbitMQ with OpenLI

[![OpenLI Tutorial 21](https://wand.nz/~salcock/openlithumbs/021.png)](https://www.youtube.com/watch?v=Ge2wLGQtKAo)

You may either watch the tutorial lesson on YouTube by clicking on the image above, or you can [download the slides](https://wand.nz/~salcock/openlitutorial/021%20-%20Combining%20RabbitMQ%20with%20OpenLI.pdf) and read them alongside the transcript provided below.

***

Hello everyone and welcome to the twenty-first and last chapter in the OpenLI training series. In this lesson, I’m going to show you how to allow your OpenLI collectors to use the RabbitMQ message broker. This will allow your collectors to buffer ETSI records in the event that your mediator is unreachable for some length of time.

***
The ETSI standards require that we take all possible steps to ensure that no intercepted communications are lost, so if the mediator is currently unavailable then the collector must hold on to those records and send them at a later time.

Normally, the collector relies on available memory on the host machine to buffer any intercept records that it has not yet sent to the mediator. The problem is, though, that memory is a limited resource. If the mediator remains down for any decent length of time then the size of the buffer is going to continue to grow and, eventually, we will exhaust the capacity of the host machine.

When that happens, the collector process will be killed and the memory will be released. All of the records that were buffered will also be lost -- quite a catastrophic outcome.

***

However, we can use a message broker like RabbitMQ to assist us by buffering records onto disk whenever the buffer appears to be growing faster than it can be drained. Because a typical host machine will have a lot more disk space available than memory, this will give you much more time for the mediator to recover before the situation becomes disastrous.

Also, since we are now relying on disk space for buffering instead of memory, our memory requirements for our collector nodes can be reduced accordingly so our collectors become less costly to deploy.

***

Let me show you how this works in practice. The diagram on this slide shows the scenario where a collector relies solely on memory for buffering.

The ETSI CCs and IRIs produced by the encoding threads are placed into a buffer in memory on the collector host. The forwarding thread will grab records from the buffer and send them onto the mediator whenever the mediator socket is available to receive more data.

If the socket is not available, either due to a connection failure or being overwhelmed, the forwarding thread will not consume records from the memory buffer and therefore memory usage will begin to grow over time.

If not resolved, the collector process will eventually be killed for consuming too much memory and all of those records in RAM will be lost.

***

Instead, we can run a RabbitMQ server on the collector host and have our forwarding thread connect to the message broker. All intercept records are then forwarded to the message broker, which will then write them to disk to ensure that the records are persisted beyond the lifetime of the message broker process.

Our mediator now also connects to the message broker and requests any available records. The broker pulls those records back off disk and sends them on to the mediator. Of course, in practice there is also some in-memory caching of recently received messages by the broker so that it doesn’t have to read off disk in situations where messages are going out as fast as they come in, but the important thing is that the overall memory consumption is limited and that there is a persistence of records that lasts beyond the lifetime of any individual process.

***

RabbitMQ server is a dependency of the OpenLI collector package, so whenever you install that package then RabbitMQ server will also be installed alongside it.

It is also already installed on the collector container in the training lab, so I can now walk you through a practical exercise to enable RabbitMQ support for OpenLI.

***

First, we’ll need to start the message broker service.

Get a shell on your collector container and start the RabbitMQ server using the ‘service’ command as shown on the slide.

***

RabbitMQ requires all clients to authenticate themselves. After all, you wouldn’t want unauthorized clients reading intercept records from your message broker.

The first thing we’ll need to create an account on our message broker is what RabbitMQ calls a virtual host, which is basically a context that can be used to limit which queues we might have access to.

In our case, we can create a context that is specific to our OpenLI deployment so we will call our virtual host “OpenLI”.

***

Now we can add a user account to the vhost that we just created. One important thing here is that you should set your username to be the same as the value of the Common Name in your SSL certificates -- otherwise RabbitMQ will not allow you to use SSL to authenticate.

The SSL certificates that I created for the lab have the common name “openli.nz”, so that has to be our username for this exercise. The password can be anything you like -- here I’m going to use the word “security” but please make sure to use something more secure when you deploy OpenLI for real!

The actual command to create the user is shown on the slide: rabbitmqctl add_user followed by the username in quotes, then the password in quotes.

***

The next step is to give our new user permission to access the OpenLI vhost. We’ll need both read and write permissions -- the OpenLI collector is going to be writing, the mediator will be reading.

To keep things simple, we’ll just give the new user full global permissions, which we do using the command shown on the slide: rabbitmqctl set_permissions -p, followed by our vhost name, then the username, and finally three instances of .* each wrapped in quotes.

***

For extra security, we are going to configure our RabbitMQ instance to support authentication using SSL.

First, we’ll need to enable the SSL authentication plugin for RabbitMQ -- for whatever reason, SSL is not enabled in RabbitMQ by default. You can do this by running the command shown on the slide: rabbitmq-plugins enable rabbitmq_auth_mechanism_ssl.

***

Now that the plugin is loaded, we can go ahead and update the RabbitMQ configuration to enable SSL authentication.

To do this, you’ll need to open the file /etc/rabbitmq/rabbitmq.conf using your preferred text editor. In a fresh RabbitMQ install, this file most likely won’t exist yet so don’t be alarmed if you end up having to create it.

***

You’ll need to add several lines of config to the file. I’ve shown some relevant config for the training lab on the slide, but you may need to adapt this slightly when you deploy onto your own network.

***

For instance, one thing that you might want to change is the port number that the RabbitMQ service listens on for your client connections. The default is 5671, but you are welcome to change that if necessary.

***

Your RabbitMQ server will also need access to your SSL certificates to be able to perform SSL authentication. For the training lab container, the files are located at the paths given on the slide, but obviously if your files are named differently or located elsewhere then you’ll need to update these options accordingly.

The other options on the slide should not need to be modified at all, though.

***

Just to make your life a little bit easier, I’ve already included a copy of the RabbitMQ config file on the collector container for you.

You just need to copy the file from the home directory into /etc/rabbitmq, rather than creating a file and adding all of the configuration into it.

***

Once you’ve done that, you will need to restart the rabbitmq server to apply the new SSL configuration. As with the OpenLI services, you’ll need to use a custom script called stop_rabbitmq.sh to stop the message broker on the lab container, then you can use the standard systemd start command to restart RabbitMQ.

For your real deployment, the systemd restart command will do the job in a single step.

***

Now that RabbitMQ is prepared, we can update our OpenLI collector configuration to enable RabbitMQ as a message broker. Remember that this configuration is found in /etc/openli/collector-config.yaml.

***

The first option that you’ll need to set it is the “RMQenabled” option, which will currently be set to false. Change this to “true” to tell your collector to forward ETSI records to RabbitMQ instead of to the mediator directly.

***

Next, we will need to provide the username and password that will be used to authenticate against the RabbitMQ service. These will be the same credentials that we provided when we created our RabbitMQ user a few slides back.

Specifically, in my case, I would need to set the RMQname option to the username “openli.nz”.

***

And the RMQpass option to the password “security”.

***

Finally, we need to tell OpenLI which port our RabbitMQ service is listening on for client connections. This is the same port number that we had in rabbitmq.conf, so it will be 5671 unless you modified it for some reason.

***

Now we can restart the OpenLI collector, using the same method that we have done several times before already.

Once it has restarted, take a look in the collector logs to confirm that the collector is now using RabbitMQ -- you should see a message stating that the collector has connected to an RMQ instance.

***

Now that the collector is set up to push intercept records into RabbitMQ, we now need to configure our mediator to pull the records from the message broker.

Get a shell on your mediator container and open up the OpenLI configuration file at /etc/openli/mediator-config.yaml.

***

First, you’ll need to add the exact same four RMQ configuration options that we put in the collector config file.

In other words, set RMQenabled to true, add the auth credentials for the openli.nz user and make sure that the RMQport is set correctly.

On top of that, you should set the RMQSSL config option to be true -- this will force our mediator to use TLS when communicating with the RabbitMQ service.

***

The second option to add is RMQheartbeatfreq, which specifies how often in seconds the mediator should attempt to send heartbeat messages to check that the connection to the message broker is still working. I’ve set this to 30 seconds, which is a reasonable default.

Setting this option to zero (or leaving it out altogether) will disable heartbeats -- the main impact of this is that the mediator will not be able to detect if the connection to the RabbitMQ server has failed unless the underlying TCP session itself ends.

***

After making those configuration changes, you will need to restart the OpenLI mediator service.

Once you do so, you should examine the mediator logs to confirm that the RabbitMQ connection is established. The key message that you are looking for is the “RMQ Registered consumer” message -- if you see that, then RabbitMQ is working.

If the connection attempt fails for some reason, you should see an error message instead that will hopefully explain what went wrong.

***

Now that OpenLI itself is happy that both components have connected to the message broker, it would be a good idea to repeat some of the interception exercises from previous lessons, just to confirm that everything is functioning as expected.

As long as you see the expected IRIs and CCs on your agency handovers, then you can assume that the RabbitMQ broker is functioning correctly.

If not, then you’ll need to do some careful debugging. The first place you should look is the component logs themselves, which may contain error messages if the problem is with your OpenLI configuration.

The RabbitMQ logs in /var/log/rabbitmq on the collector container may also provide some insight into what might be causing the issue.

If neither of those is helpful, then you may need to go back to the configuration files and look very carefully for any typos or errors compared with what I’ve provided on these slides.

***

If you need some more detailed documentation of the RabbitMQ support in OpenLI, you can find it on the OpenLI wiki at the URL shown on the slide.

There are also a number of other pages on the wiki that you may find useful -- they should be listed in the table of contents on the right hand side of any wiki page.

***

And that finally brings us to the end of the OpenLI training series. I hope these lessons have been helpful to you, and that they haven’t been too painful to endure.

We may create additional lessons for some more advanced topics in the future, but for now you should now have all of the skills that you need to go ahead and deploy OpenLI on your own network.

I’d like to thank you for taking the time to learn more about OpenLI and I sincerely hope that the software will be useful to you. If you have any questions or comments about OpenLI, or this tutorial, please feel free to send us an email at the support address shown on the slide.

Thanks again, and goodbye for now.






