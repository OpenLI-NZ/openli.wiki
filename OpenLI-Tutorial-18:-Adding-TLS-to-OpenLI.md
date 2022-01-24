## OpenLI Tutorial 18: Adding TLS to OpenLI

[![OpenLI Tutorial 18](https://wand.nz/~salcock/openlithumbs/018.png)](https://www.youtube.com/watch?v=CdE_9VGqhaE)

You may either watch the tutorial lesson on YouTube by clicking on the image above, or you can [download the slides](https://wand.nz/~salcock/openlitutorial/018%20-%20Adding%20TLS%20to%20OpenLI.pdf) and read them alongside the transcript provided below.

***

Hello again everyone and welcome to the eighteenth chapter of the OpenLI training series.

The next few lessons in this series are devoted to improving the security and robustness of your OpenLI deployment, starting with showing you how to use TLS to encrypt OpenLI’s internal communications.

***

As you can imagine, the messages that are passed between OpenLI components can contain some fairly sensitive information that ideally should not be public knowledge.

The most obvious example would be the identity of any intercept targets, as surveillance is a lot less effective if the target suspects that they may be under investigation. We also have to consider any intercepted communications as also being potentially sensitive (especially if the target is actually innocent).

Finally, the OpenLI components may also be exchanging details about the core network infrastructure, such as server IP addresses, that the network operator might consider sensitive from a commercial or security perspective.

***

Now of course, all of your OpenLI components should be communicating with one another over an internal private network, which reduces the threat surface quite a lot. But that still means that those communications would be visible to employees from inside your organization, which could allow someone to leak interception details to someone who shouldn’t have them.

***

Allow me to demonstrate what I mean. Log on to your collector container and use the stop collector script to halt the service.

***

On a second terminal, log on to your provisioner container and start running tracepktdump to capture traffic on the eth1 interface.

The command is shown on the slide.

***

Now switch back to your collector container and restart the collector service.

***
Return to the tracepktdump you started on the provisioner and look at the dumped content for the second most recent packet. Below the TCP/IP headers, you should see something similar to what is shown on the slide.

***

The key thing I want to highlight here is the plaintext content that you can see on the right hand side of the output.

You will be able to see usernames from the IP intercepts that you configured in previous exercises, alongside an agency ID -- so you can infer who is an intercept target and potentially which agency requested it. You can also see the IP addresses of all the SIP and RADIUS servers that have been added to OpenLI, which may not be ideal either.

***

Sending sensitive information as plain text is bad, so we would be much better off if we were able to encrypt the content of these communications instead.

This would mean that the intercept instructions being sent by our provisioner can not be parsed by any third parties, as long as you keep the encryption keys out of their hands.

***

To enable encryption in OpenLI, you are first going to need to create some SSL certificates. These certificates are used by the components to establish trust with one another and from there, negotiate an encrypted communication channel.

Each OpenLI component (provisioner, mediator and collector) is going to need its own certificate.

***

Explaining the intricacies of SSL certificates, certificate authorities and signing is a bit beyond the scope of this tutorial, and I would hope that most of the audience already has a reasonable knowledge of this topic anyway.

However, here is a very brief overview of what you would need to do to generate a suitable certificate for a OpenLI component that you are deploying on your network.

First, you generate a certificate signing request on the component itself, using your preferred SSL tool. OpenSSL is perfectly suitable for this purpose.

You would then pass that request on to a trusted certificate authority for them to sign. The authority will charge you some amount of money for the signing.

Once the certificate is signed, you’ll be able to install the signed version on your OpenLI component.

***

Signing certificates with Let’s Encrypt is also an option, but do bear in mind that your OpenLI components shouldn’t be reachable from outside your network which means that the standard HTTP challenge that Let’s Encrypt uses to validate your certificate ownership won’t be suitable. 

You can instead request the DNS challenge and add a corresponding TXT record for each component into your DNS zone -- again not something that I have time to explain here, but this is very well documented on the Internet.

***

The last option, which should only be considered as a last resort, is to sign the certificates yourself using your own untrusted certificate authority. This will work, but you can expect any third-party tools that inspect your certificates (including curl) to complain about them.

For simplicity's sake, we are going to be using self-signed certificates in the OpenLI training lab but I have to strongly recommend that you use a trusted signatory for your real deployment.

***

To save time, I’ve already generated and self-signed the certificates for each of the OpenLI components in the training lab. Whatever you do, do NOT copy these certificates off the containers and use them in production.

Remember, when it comes time to do your own deployment, you will need to create and sign a fresh set of certificates, copy each certificate onto the appropriate component and make sure that the certificates have suitable permissions applied to them so that they can’t be easily copied by an unauthorized person.

***

Now that we have certificates in place, we just need to update our OpenLI configuration files to tell them where the certificates are. Once we do that, TLS will be enabled and our internal communications will be encrypted.

***

We’re going to start with the provisioner. Get a terminal shell on the provisioner container and open the provisioner configuration file in your preferred text editor.

***

Inside the config file, you should see three commented out options called “tlscert”, “tlskey” and “tlsca”.

***

Update the “tlscert” option with the path to the signed certificate for the provisioner. On the training lab container, the certificate is located in /etc/openli/ssl/provisioner-crt.pem.

***

Now add the path to the private key for that certificate to the “tlskey” option. This file is located in /etc/openli/ssl/provisioner-key.pem.

***

The third option, “tlsca”, must be set to point to the certificate for the issuing CA. This file is located at /etc/openli/ssl/ca-crt.pem.

***

Finally, you need to uncomment all of the TLS options by removing the # character at the start of each line. This will result in the TLS config being applied next time you restart the provisioner.

***

When you are ready to enable TLS, stop the provisioner using the custom script on the provisioner container and then restart it using systemd.

Now let’s take a look at the provisioner logs and see whether it worked.

***

Unfortunately, even if you followed my instructions absolutely correctly, you will see some error messages much like these ones on the slide.

What did we do wrong?

***

But for now, I’m going to leave you in suspense and defer the problem until our next lesson, where we will complete the roll-out of encryption to our OpenLI training lab and confirm that the messages sent by OpenLI are now encrypted.

Afterwards, I will also show you how to apply encryption to the REST API and how that affects the intercept configuration requests that we have learned how to make in previous lessons.

Until next time, take care and I’ll see you again soon.



