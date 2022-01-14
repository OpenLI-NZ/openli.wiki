## OpenLI Tutorial 12: Running a VoIP Intercept

[![OpenLI Tutorial 12](https://wand.nz/~salcock/openlithumbs/012.png)](https://www.youtube.com/watch?v=TuVQFCLEWGw)

You may either watch the tutorial lesson on YouTube by clicking on the image above, or you can [download the slides](https://wand.nz/~salcock/openlitutorial/012%20-%20Running%20a%20VoIP%20Intercept.pdf) and read them alongside the transcript provided below.

***

Welcome to the twelfth lesson in the OpenLI training series. Our goal today is to finally perform our first interception using the OpenLI training lab. You will also learn how to interpret the records that are received by the mock agency, and we’ll use that newfound knowledge to validate the resulting intercepted data.

***

In the previous lesson, you used the OpenLI REST API to configure a VoIP intercept for the first time. In a real-world OpenLI deployment, that would be the only task that you would need to do for the interception to commence as your existing collectors would already be capturing mirrored SIP and RTP traffic.

Any future VoIP calls made by or to the intercept target would then automatically get intercepted by any collector that sees them.

***

But in the case of the training lab, things are a bit different. The lab collector is not connected to an operational network and therefore is currently not seeing any useful traffic on its capture interface.

Instead, we will need to manually generate and inject some VoIP traffic to be able to see our configured intercept in action.

***

To do this, we’re going to use another of the libtrace tools, called tracereplay. The name is very apt: tracereplay can take any packet capture trace, such as a pcap, and will replay the packets in that trace onto a network interface.

Everything from the IP layer up is preserved from the original captured packets, including IP addresses, ports, and packet content. Tracereplay will also preserve the original inter-packet timing, but also allows you to speed up the replay by a fixed factor using the -X command line option.

These features make tracereplay an excellent option for testing and validating OpenLI deployments. You can take pcaps of traffic from your own network and replay them into your collectors to create repeatable and representative test cases.

***

For the purposes of these training exercises, we have included a set of anonymised pcap traces for you to experiment with on the collector container. These can be found in the /home/openli-coll/pcaps directory, and cover a variety of different interception scenarios.

For each exercise, you must use tracereplay to replay the traffic from a particular pcap file on to the eth2 interface of the collector container. You will hopefully remember this as the capture interface we specified when we configured the collector a few lessons back.

In the OpenLI training lab, the capture interface is not connected to anything else so you don’t have to worry about the replayed traffic being routed anywhere else and causing problems. But even though there is no viable destination for those packets, they will still be capturable on the sending interface eth2, so our collector will be able to see and intercept them.

***

Before we run this experiment, you may want to take some time to double-check that all of your OpenLI components are running, and that you have your tracepktdump handovers operating on the openli-agency container.

***

Ok, we are ready to go. Our intercept has been configured using the REST API, and we have a packet trace of a VoIP call involving our intercept target -- the user 12345678910.

The packet trace we want to replay for this experiment is in the file tcpsip_voip.pcap, and you can replay it when you are ready by running the command shown on the slide on your collector container.

Remember, the call is going to be replayed over the same time frame that it occurred originally, so you will need to wait a little over a minute for the tracereplay command to complete.

***

Once that is done, you can now take a look at the output produced by your tracepktdump instances on the openli-agency container.

It’s probably a lot to take in right now, so I’ll walk you through how to interpret the intercept records that you are seeing on the agency container.

We’re going to start with the output for HI2 and I’m going to try to explain the most recent intercept record to you. Since the record is fairly large, this explanation will be split into several parts, starting with the PS Header portion of the record.

Once you feel like you have a decent understanding of the last IRI record, feel free to scroll further back up and inspect some of the other records as well.

***

So here is the PS header portion of the most recent IRI record that you should be seeing as output for your HI2 receiver. All ETSI IRIs and CCs for packet-capture intercepts will begin with the PS header, so you’ll be seeing this a lot in the future.

Do note the indentation here -- the ETSI record format is very hierarchical and structured, and each level of indentation represents another layer of structured hierarchy. It’s not crucial for you to understand this structure fully. The main thing to remember is that some fields displayed here are purely structural, and do not have corresponding values.

***

The very first line of tracepktdump output for an intercept record is the time that the record was received by tracepktdump, in the local time zone for the agency container. This will likely be UTC unless you’ve otherwise adjusted the locale for the container.

***

Here we can see the LIID for our VoIP intercept, which matches what we configured in the last lesson.

***

The authcc and delivcc properties also appear in the PS header, at the indicated locations.

***

The operator ID that was specified in the collector configuration file can also be found encoded into the PS Header.

***

As are the network element ID and the intercept point ID from that same configuration file.

If you choose not to set an intercept point ID, then this field will be missing from the PS Header entirely.

***

This seemingly random number is the Communication Identity Number that has been assigned to this particular call. It has been derived from a hash of the SIP Call ID, so should be relatively unique but consistent across all IRIs for the same call.

***

Here, we can see the sequence number for this IRI which indicates that this is the eighth record generated for HI2 for this particular intercepted call. Remember that if the CIN changes then the sequence number count is reset -- you will see instances of this occurring if you scroll back through the earlier HI2 output.

***

Lastly, you can see that a timestamp is also embedded in the PS Header itself. This is the time that the corresponding SIP packet was captured by the collector itself, and is expressed as a Unix timestamp at microsecond resolution.

***

That’s the PS header dealt with for now. Following that comes the IRI payload section of the IRI record.

***

There’s actually only a very small number of fields in this part of the record that are relevant -- most of what is displayed on your terminal is structural rather than informative.

***

The most important fields to be aware of are the source IP address for the intercepted SIP packet, which in this case corresponds to our SIP server.

***

And the destination IP address, which presumably corresponds to our intercept target.

***

After that, comes the intercepted SIP packet itself. Unfortunately, there is far too much content here for me to fit on a slide nicely.

However, SIP is text-based protocol so you should be able to look at the remaining output on your terminal and interpret much of the content yourself -- just look at the ASCII translation of the hexadecimal bytes that is rendered on the right side of your terminal.

***

If you know enough about SIP, you should be able to recognise some particular pieces of information that are present in the intercepted SIP content, and that will help you confirm whether the packet has been correctly intercepted (and if anything might be missing).

For instance, the series of commands and reply codes at the beginning of each SIP message should conform to the expected behaviour of a SIP transaction.

You will be able to see the target’s phone number in some of the SIP messages, such as the REGISTER and INVITE commands. When the call is initiated, you will also discover the phone number of the other party, which is 0800 000 000.

The expected realm, “example.com”, will also appear in Authorization segments of certain SIP messages.

If you are able to interpret the SDP content that is present in some SIP messages, you may also recognise the IP addresses and port numbers that are being exchanged to set up the RTP streams for the call.

You may also notice the relationship between Call ID values in the SIP content and the communication Identity number reported in the corresponding PS Header. Whenever the call ID changes, the CIN should also change.

***

Now, let us turn our attention to the HI3 records that we received on the other tracepktdump instance. Once again, I’m going to specifically walk you through the most recent record, but that should be enough for you to be able to also interpret the earlier ones.

***

We start again with the PS Header. This contains all of the same fields that we saw on HI2, so there shouldn’t be anything particularly new here for you.

***

The main difference here is that the CIN does not match the one from the HI2 record that we inspected earlier. Normally, this might be a concern -- after all, the CINs are supposed to be consistent for both handovers.

The discrepancy is explainable, though. Some SIP transactions, most notably those related to registering a client with the server, do not result in any communication content taking place. So we can have IRIs with a distinct call ID, and therefore a distinct CIN, which do not have any corresponding records via HI3.

If you scroll back up through the HI2 output, you’ll eventually find some IRIs that do have the same CIN as this HI3 record -- these were the SIP messages for this particular call, and those subsequent IRIs were generated from later SIP messages that did not cause a call to take place.

***

The other difference to point out is that there tend to be a lot more CC records for a VoIP intercept than IRIs. Our intercepted call consisted of 3,950 RTP and RTMP packets, each of which generated a CC record.

***

Following the PS header, our CC next contains fields describing the CC payload. In fact, there is very little of interest encoded in these fields directly, but I’m going to show them here for the sake of completeness.

***

Here it is -- as you can see, there’s not a lot going on here.

***

But there are a couple of useful fields hiding in this section of the CC record. The first is the payload Direction field which states whether this particular packet was sent to or by the intercept target.

***

The other is the MMCC Protocol, which identifies the upcoming packet content as being RTP payload.

***

Which leads us into the remainder of the CC record, which contains the packet that was captured as it appeared on the wire, starting from the IP header. So the agency will receive the full IP header, UDP header and the application layer payload.

As you may know, the RTP payload is encoded in binary rather than text, so we won’t be able to interpret the payload through casual inspection like we did with the SIP content in the IRIs.

***

Here is the captured packet as it is rendered by tracepktdump -- fortunately, this packet is small enough that I can fit the entire thing on a slide.

***

The most important things here are the IP addresses and port numbers. If you were to go back to the corresponding IRIs and parse the SIP messaging for this call carefully, you would see that these addresses and ports match those that were announced during call establishment.

***

And with that, congratulations! You have successfully performed your first intercept using the OpenLI training lab. You’ve learned how to use tracereplay to inject past traffic onto your capture interface, and how to use tracepktdump to receive and parse the ETSI records emitted by OpenLI.

You’ve also been exposed to decoded versions of ETSI records and been able to confirm that your intercept has taken place in accordance with the configuration we applied in the last lesson. I’ve shown you how to inspect the records on both HI2 and HI3 and explained the meaning of all of the relevant record fields for a VoIP intercept.

***

Now it is time to start considering other types of intercepts and how to go about configuring and validating those in OpenLI.

In the next lesson, we will move on to learning about IP intercepts and in particular we will perform an exercise to configure and run an IP intercept where the target has been assigned a static IP address. In practice, there are only marginal differences between a static IP intercept and a VoIP intercept so this should not be too difficult for you at this stage.

Thanks for paying attention and I look forward to seeing you again for the next lesson.
