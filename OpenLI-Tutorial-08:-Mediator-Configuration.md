## OpenLI Tutorial 08: Mediator Configuration

[![OpenLI Tutorial 08](https://wand.nz/~salcock/openlithumbs/008.png)](https://www.youtube.com/watch?v=C6JfVSfu6FA)

You may either watch the tutorial lesson on YouTube by clicking on the image above, or you can [download the slides](https://wand.nz/~salcock/openlitutorial/008%20-%20OpenLI%20Mediator%20Configuration.pdf) and read them alongside the transcript provided below.

***

Hello once again, and welcome to the eighth lesson in the OpenLI training series. In the previous lesson, I showed you how to configure and start the OpenLI provisioner -- today, we are going to do the same for the mediator component.

If you managed to get the provisioner up and running then you should have few problems doing the same with the mediator. In fact, you will likely notice that many of the steps I describe here are very similar to what you’ve already done.

So let’s get into it…

***

Again, before we start let’s just remind ourselves of the role of the mediator. This is the component that is going to be pushing the intercepted traffic to the LEAs using the corresponding handovers. The traffic is delivered to the mediator, already encoded and ready to send, by the collectors. The mediator must establish and maintain the handovers, and push the received intercept records onto the right handover. Internally, of course, it is a bit more complicated but that’s really all that a user has to know about the mediator.

***

First off, let’s log in to the mediator container in the OpenLI training lab. The command is exactly the same as the one we used for the provisioner, with the exception that the container is called “openli-mediator” instead of “openli-provisioner”.

Assuming that worked, you should now have a root shell within the running container, with your current working directory set to /home/openli-med.

***

Like the provisioner, the mediator will be running a listening socket -- this time to listen for connections from collectors that will want to send intercepted traffic to the mediator.

To configure that socket, we are going to need to know which IP address we want the socket to listen on. We can employ the same technique as we did with the provisioner to get the IP address on eth1, using the “ip addr list” command.

***

I’ve highlighted the mediator’s address on the openli-lab network, as assigned by docker when the setup script created our containers. In this example, the mediator has the .4 address whereas my provisioner was located on .3.

Again, your address numbering may differ slightly but it shouldn’t matter as long as both components have an address on the same subnet.

***

Now, go ahead and open the mediator configuration file in your preferred text editor. As before, you’ll find the configuration file in /etc/openli -- this time, it will be named “mediator-config.yaml”.

When you open the file you should see something like what is shown on the slide -- there’ll be additional lines of commented-out config below that, but those can be ignored for now.

***

The first thing we are going to do is set the `listenaddr` option to be the IP address that we discovered a couple of slides back. For my mediator, I will do this by substituting the <MEDIP> token with 172.19.0.4. This is the IP address that our collectors will be connecting to when they want to send intercepted traffic to the mediator.

***

I’ve highlighted the changed option here for you, just in case it is not obvious from my verbal explanation.

***

Next, we need to tell the mediator where the provisioner is located, so it can connect and receive instructions from it. Hopefully, you remembered the IP address that the provisioner was configured to listen on in the last lesson -- you’ll need to set the `provisioneraddr` config option to that value now.

***

In my case, the address was 172.19.0.3 and I’ve put it in place of the <PROVIP> token that was originally in the config file.

***

We also need to specify the port number that the provisioner is listening on for mediator connections -- I used 9002 when I configured this socket on the provisioner in the last lesson.

***

This port number goes with the `provisionerport` configuration option, alongside the provisioner IP address.

***

Now, we should choose a port number for our mediator to listen on for those incoming collector connections. As with the provisioner ports, you can choose any port number over 1024 that you are not currently using for anything else.

***

For this demonstration, I decided to use port 12009 so I can now set the `listenport` configuration option to that value.

***

Just like so -- our mediator is now configured to listen on 172.19.0.4 port 12009 for connections from collectors, and will attempt to connect itself to the provisioner on 172.19.0.3 port 9002.

***

You’ll notice that there are two other configuration options that have placeholder tokens remaining.

The first of these is the operator ID -- a unique identifier for your network that will be included in any intercept records or LI-related messages that are sent to the agencies. This will allow the agencies to examine any data that is sent to them by your mediator and associate it back to your network. Ideally, the identifier would include your organization or network name in there somewhere and must be no longer than 16 characters.

The second option is the mediator ID, which is used internally by OpenLI to uniquely identify this particular mediator within your deployment. You’ll see this used later on when we actually provision an intercept, as part of this process will be specifying which mediator the intercept records should end up at.

Most deployments will have just one mediator, in which case you just have to simply choose a number between 0 and 1,000,000. If you end up having multiple mediators, then you’ll also need to make sure each mediator has a distinct ID number.

***

Based on that explanation, it should be pretty obvious which option in the config file should be used to set each identifier.

***

In this particular example, I’ve decided to use “WAND” as my operator ID, because that is the name of my organisation. For the mediator ID, I’ve chosen 1 because that is going to be easy to remember when it comes time to provision some intercepts.

***

And now our job here is done and we’re ready to start the mediator service.

***

Just as we did with the provisioner, we’ll first want to update our rsyslog daemon to write OpenLI logs into /var/log/openli. The process is the same as before, except this time we’re copying over the rsyslog config with “mediator” in the name.

Don’t forget to use the special script on the container to stop the rsyslog service properly!

***

And again, starting the mediator service works just the same as it did with the provisioner service. Assuming that all went smoothly, it is still a good idea to investigate the logs and make sure that there are no obvious errors.

***

Here’s an example of the logging messages for a mediator that has started successfully.

***

The key lines to note here are the one where the mediator announces that it is listening on the IP address and port that we configured for it earlier, and the one stating that the mediator was able to successfully connect to the provisioner.

***

In this example, I’ve configured the wrong port number for the provisioner connection. Instead of connecting to the mediator socket, I’ve accidentally put in port 9001 which is the collector listening socket.

***

The key message here is the one that says the mediator has disconnected from the provisioner. The mediator should always be connected to the provisioner, and any disconnection is something that would warrant further investigation.

***

You can check the logs on the provisioner as well to confirm that the mediator has connected successfully. For each mediator that you have, you should see a log message much like this one in the provisioner logs. If there was an error, you should see some more detailed messages that might indicate the source of the problem.

***

Lastly, to stop the mediator service, you would use the same techniques that we covered when we talked about the provisioner.

Once again, we have a custom script on the container that will force the service to halt because systemd is not reliable within a container. In your real deployment, a systemd stop command should be sufficient.

***

And that brings us to the end of another lesson -- hopefully you’re starting to feel pretty comfortable with configuring and running the OpenLI services by now.

We have one more OpenLI component to configure and start: which is the collector, and that will be the subject of our next chapter. For now though, grab a drink, take a quick break and I’ll see you in the next lesson.


