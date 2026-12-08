## Version 1.1.24 -- soon

  * Collector: fixed bug where fragmented vendor mirrored packets were not being reassembled prior to interception, resulting in truncated payload being delivered via the OpenLI handovers.
  * Debian: fix packaging bug where the collector package was not requiring tcmalloc as an explicit dependency.
  * REST API: GET responses for the collectors and mediators endpoints now include a lot more detail about the current configuration and state     of each component, including the status of their various external connections (e.g. handovers, RMQ sockets, and inter-component communication channels).
  * REST API: API user accounts may not have one of three roles: admin, system, and intercepts. Certain API actions are now restricted to particular roles, i.e. "risky" actions that may disrupt ongoing intercepts are now limited to users with the "admin" role.
  * REST API: added ability to toggle whether a collector uses RMQ for forwarding via the REST API.
  * REST API: added ability to toggle whether a collector or mediator uses TLS for their communication with each other (admin only).
  * REST API: added ability to modify (most) mediator configuration.
  * REST API: added ability to modify config options relating to email interception (session timeouts, default domain, etc).
  * REST API: added ability to modify configuration options for collector inputs (e.g. thread counts, filters, hasher) -- admin only.
  * REST API: added ability to modify the number of worker threads of all types on a collector (forwarding threads, SIP workers, etc.) -- admin only. Note that changing these will restart the collector process, so use with caution.
  * REST API: added ability to view, add, or remove vendor mirror configuration for a collector.
  * TLS: fix bug where TLS was always enabled by default for collector forwarding connections, even if no certificates were provided, which prevented those connections from functioning without additional config.
  * Email: fix crash if an email ingestion service is running on a collector, but no email worker threads are running to process anything received by the ingestion service.
  * Vendor mirrors: collectors will now use information from any concurrent RADIUS traffic to correctly set the direction for CCs derived from JMirror or Cisco Mirror encapsulated frames.
  * Vendor mirrors: ensure IRIs derived from RADIUS and CCs derived from vendor mirroring use the same CIN when intercepting a target session.
  * Collector: fix incorrect key construction when attempting to match an IPv6 address against subnets that belong to intercept targets.
  * Collector: fix bug where all IPv6 IPCCs were assigned the same direction value.
  * REST API: include inactive collectors and mediators in responses to GET requests for their respective endpoints.
  * Collector: fix incorrect encoding of IP IRIs that include multiple entries in the otherTargetIdentifiers sequence.
  * Mediator: emit regular log messages with counts of the number of IRIs and CCs that are seen by both the collector receive and LEA transmit threads, as well as the pcap disk output thread, for each active LIID. Enabled by default, but can be disabled.
  * Provisioner: prevent connections from collectors from falling back to plain text if the TLS handshake fails; instead, drop the connection entirely.
  * Collector: fix bug that was treating any IPv6 static IPs that did not have an explicit prefix length as /12s instead of /128s.
  * Collector: fix potential crash bugs in the SCTP workers due to a lack of rigorous bounds checking while parsing headers.
  * Collector: fix potential crash bug if a RADIUS message has a large number of AVPs that are treated as identities.
  * Collector: fixed several potential memory errors in the GTP parsing code.
  * REST API: fix bug where the mediators endpoint would return a 404 if the client database was not configured on the provisioner.
  * Provisioner: enable the client database by default, and added a config option to disable it if opt-out is required.

## Version 1.1.23 -- 2026-10-15

Thanks to Jason Van der Schyff for contributing the code to add the authCC to the intercept "key".

Thanks to Pawel Jablonski for assisting with diagnosing many of the performance issues fixed in this release.

  * Intercepts are now keyed by (LIID, authCC) rather than just LIID, to support cases where multiple jurisdictions happen to use the same LIID.
  * Fix bug where the REST API would reject requests to modify an existing intercept if the 'agencyid' was not present in the message body.
  * Fix bug where omitting the 'mediator' or 'outputhandovers' fields from the body of a PUT request sent to an intercept endpoint in the REST API would cause those fields to be reset to their default values.
  * REST API: fix bug where changes to handover ports or IPs would not be propogated to the mediator.
  * SIP: reduced the timeout for a completed call from 30s to 5s, to reduce the amount of useless zombie session state that is retained by a collector.
  * Fix bug where static IP interception would cease if the username for an active IP intercept was modified via the REST API or via a SIGHUP config reload.
  * Provisioner: fix segfault when a JSON field received via the REST API is not able to be parsed (e.g. a string value is received for a numeric field).
  * Mediator: fix bug where the internal RabbitMQ queues that serve the pcapdisk thread are not re-registered if they are closed due to an error.
  * Mediator: improve error logging when an internal RabbitMQ queue is not able to be declared.
  * Mediator: fix bugs that would cause the pcapdisk thread's RabbitMQ queues to disconnect due to timing out, especially when under heavy traffic loads.
  * Mediator: ensure file rotation triggers are halted for intercepts that have been withdrawn.
  * Mediator: fix bug where the pcapdisk thread would try to deregister RMQ handles for intercepts that were never assigned to it.
  * Mediator: set explicit prefetch limits for all internal RMQ queues so that they do not overwhelm their own TCP sockets under load.
  * Mediator: fix bug where the pcapdisk output thread could hang if the record length was stored at the very end of an export buffer.
  * Mediator: fix high CPU use by the pcapdisk thread.
  * Mediator: improve performance by caching the last LIID state lookup.
  * Mediator: improve pcapdisk performance by removing unnecessary buffering layer.
  * Mediator: improve performance by recycling ring buffer slots in the collector receive threads.
  * Collector: reduce lock contention when updating statistic counters.
  * Collector: improve performance by caching the last lookup in various LIID-keyed maps throughout the packet processing pipeline.
  * Collector: improve performance by ensuring that we detect cases where certain processing tasks are unnecessary (e.g. skipping lookups in maps that we know are empty, skipping duplication of intercept parameters that are not used for certain intercept types, etc.)
  * Collector: replace fixed length post-block delay in the sequence tracking thread with a yield and place a limit on the number of attempts to publish a job to a full queue.
  * Collector: improved performance by allowing packet processing threads to use batching to publish multiple consecutive packets with a single call to ZMQ rather than 1 ZMQ call per packet.
  * Collector: increase queue sizes for internal ZMQ sockets to improve ability to withstand microbursts.
  * Collector: intercepts being written to the pcapdisk agency no longer generate useless CIN reset encoding jobs.
  * RADIUS: detect Acct-Response earlier so as to avoid wasting cycles on decoding useless AVPs.
  * RADIUS: fix bug where NAS IP was not being used to differentiate sessions like it should have.
  * RADIUS: general performance improvements by removing/replacing wasteful string operations and caching previous lookup results.
  * Collector: remove duplicate lookups when determining if a packet matches a defined core server.
  * Collector: cap the number of messages from the sync thread that a packet processing thread will process in a single pass, so that large volumes of sync messages won't disrupt packet processing.
  * Collector: fix bug where recycled packet structures from the sync thread were never consumed by the packet processing threads.
  * Collector: sending a packet to the sync thread no longer blocks; if the sync thread is too busy to receive the packet, it is dropped.
  * Collector: remove unnecessary usleep in the sync thread when the thread has no immediate work to do.
  * SIP: fix crash when the URI in a Proxy Authorization header does not include a realm.
  * RADIUS: fix bug where an Accounting-Request would not trigger a Begin IRI if the session had an unanswered Access-Request.
  * RADIUS: add heuristic that infers whether an assigned address in an Access-Accept message is static or from a dynamic pool.
  * RADIUS: add support for Framed-Netmask, Framed-Route and Framed-Pool attributes, as well as their IPv6 equivalents.


## Version 1.1.22 -- 2026-09-23

  * **Critical:** Fix bug introduced in 1.1.21 where the contents of some CCs contained random bytes rather than the actual intercepted IP payload.
  * Fix bug where the collector could crash when updating its CIN state database due to a race condition.
  * Add extra guardrails to protect against (unlikely) memory errors in the code paths for GSM SMS, X2/X3 and SMS content masking.
  * Fix bug where masking SMS content for one intercept could also end up masking the SMS content for other intercepts that have the same target, even if they did not want the message content to be masked.
  * Fix some incorrect length validations when parsing E-UTRAN-FDD location fields.
  * Fix some mismatches in how IPv4 subnet masks are expressed that was causing some encoding performance optimizations to be missed.
  * Intercepts with an authorization country code of CH no longer emit CIN reset records if the collector restarts; instead we introduce a large sequence number gap to indicate that there was a break in the interception for that session.

## Version 1.1.21 -- 2026-09-16

  * Add ability to configure specific IP prefixes that should be automatically excluded from IP CC interception (credit for this
    feature goes to Pawel Jablonski).
  * IMAP: fix segmentation faults due to bad pointer arithmetic in the IMAP protocol parser.
  * Email: fix buffer overflow bug when decoding authentication tokens.
  * Collector: fix bug where uninitialized memory was inadvertently being used for calculating CC payload digests instead of the actual CC content.
  * REST API: don't return an error if no collectors are currently connected to the provisioner when a GET request is issued to the collectors/ endpoint -- instead, return an empty array.
  * SIP: fix segfault in cases where a session contains multiple BYE commands.
  * SIP: fix crash if the authcc or delivcc for an intercept happens to be NULL.
  * SIP: fix erroneous "VoIP sessions ended" statistics caused by completed sessions being counted multiple times.
  * Collector: improve performance by trying to send more data to the mediator for each transmit attempt.
  * Collector: fix deadlock when trying to exit while under heavy load.
  * Fix bugs that were causing TLS sessions between OpenLI components to break down under certain specific circumstances.
  * Mediator: fix bug where a producer thread would repeatedly disconnect from the internal RabbitMQ if it encountered a temporary issue (e.g.
    the queue buffer was full).
  * Mediator: increase maximum size of buffer for receiving data from the collectors, which should improve performance under heavy load.
  * Mediator: fix bug where an LEA handover thread would not properly reset its internal RabbitMQ acknowledgement when reconnecting to the
    internal RabbitMQ, leading to repeated failures to acknowledge new data.
  * Mediator: fixed bug where an LEA handover thread would permanently shut down if a connection attempt failed in a way that was erroneously
    deemed to be unresolvable.
  * Mediator: reduce CPU usage of the pcap thread when it is idle.
  * Mediator: reduce CPU usage of LEA handover threads when idle.
  * Mediator: improved performance of collector receiver threads through more efficient and dynamic management of intercept records held in
    memory.
  * Fix death spiral that can occur if a collector or mediator has to expand an export buffer to accommodate a large volume of traffic.
  * Collector: add worker threads for processing packets using SCTP for transport (e.g. SIGTRAN).
  * Mediator: replace any '/' or '\\' characters in an LIID before using the LIID in a pcap output filename.
  * Collector: fix bug where encrypted intercepts would occasionally produce no records for VoIP intercepts.
  * Replaced init.d scripts installed by our Debian packages with systemd service files.

## Version 1.1.20 -- 2026-07-28

Thanks to Pawel Jablonski, Jason van der Schyff and Laura Domínguez Céspedes for their contributions to this release.

  * Collector: fix bugs in IP fragment reassembly code that would cause crashes or malformed reassembled packets.
  * Removed certain assertions in the collector and mediator that would cause crashes if their rare condition was actually met.
  * TLS: misconfigured keys or certificates will now trigger a fatal error, rather than silently falling back to an unencrypted connection.
  * Collector: inputs may now be manually flagged as VXLAN-encapsulated in the collector configuration. If this is done, the collector will now strip the outer VXLAN encapsulation automatically for all packets received on the input interface that match the configured UDP port.
  * TLS: fix crashing of the collector and mediator if the TLS configuration is changed and then a SIGHUP is sent to the running process.
  * TLS: fix bug where changes to TLS configuration were being ignored when a SIGHUP was received.
  * Collector: in-memory export buffers in the forwarding thread can now grow beyond 4GB without causing memory corruption.
  * Collector: improve distribution of workload across multiple forwarding threads.
  * TLS: add `tlsgroups` configuration option to support restricting key exchange to a defined set of groups.
  * TLS: add support for PQC algorithms on systems that have OpenSSL 3.5 or later.
  * Mediator: improve performance of internal RMQ by batching records on the CC and Raw IP queues.
  * Mediator: fix bug where a reconnecting internal RMQ publisher would silently fail to declare its queues, resulting in messages being discarded.
  * Mediator: improved in-memory queue management to ensure that a "queue full" event would occur less frequently.
  * REST API: add `isactive` field to each X2X3 Listener returned by the collectors/ endpoint.
  * REST API: add support for PUT method on the collectors/ endpoint, which can now be used to modify a selection of collector configuration
    properties.
  * REST API: fix memory leak on provisioner when collectors/ endpoint was queried.
  * REST API: add udpsink/ endpoint to support adding and removing UDP sinks from a collector.

## Version 1.1.19 -- 2026-06-15

  * REST API: fix bug where intercepts added via the REST API were not being assigned the correct operator ID.
  * REST API: fix provisioner crash if a new agency is POSTed without the "operatorid" field.
  * Email: fix collector crash when encoding large email CCs that require segmentation.
  * Collectors now generate CINReset messages prior to sending an IRI Begin for LIID+CIN combinations that had been intercepted by a
    prior instance of a collector that ran on this host.
  * Collector: remove timestamp field from the header of TRI segment notification messages, as the inclusion of a timestamp is not
    valid in the ETSI spec.
  * Collector: fixed infinite busy loop that could occur in forwarding threads if a TLS connection to a mediator had a full send buffer.
  * SIP: workers will no longer retain session state for REGISTER transactions in memory indefinitely.
  * Integrity checks: add support for ED448 signing keys for signature generation.
  * Integrity checks: replace incorrect implementation of signature generation with (hopefully) a correct one.
  * SIP: added configuration option to include the sessionDirection field in IPMMIRIs.
  * UDP sinks: improved throughput by adding optimizations that decrease the amount of "receive" system calls required.
  * Collector: improved performance in general through recycling of libtrace packet structures.
  * Collector: reduced duplicated packet header parsing by passing the parsing results from the packet capture threads along to the worker
    threads alongside the packet itself.
  * SIP: fix split brain bug where re-INVITEs were not being redirected to the correct SIP worker thread.
  * SIP: fix race condition that can cause call interception to fail when a collector is seeing both sides of proxied SIP session.
  * SIP: fix race condition where a duplicate INVITE could incorrectly prevent a SIP worker from recognising the 200 OK response for the
    original INVITE.
  * SIP: fix double-free crash if libosip2 failed to parse a SIP message and left its internal structure in a bad state.
  * Mediator: reduce LEA thread CPU usage when the handovers are idle.
  * Mediator: fix bug where the mediator could hang if the collector cleanup routine was called while a collector was in the process of
    connecting.
  * Provisioner: fix segfault if the configured integrity key file is absent or unreadable.

## Version 1.1.18 -- 2026-04-21

  * Collector: fix bad encoding of ASN.1 elements that were sequences of primitive types, such as emailRecipients in email IRIs and includedSequenceNumbers in integrity check PDUs.
  * Mediator: fix crash when the number of agencies is large.
  * SIP: fix call tracking problems that occur when the INVITE message is fragmented.
  * SIP / pcapdisk: ensure that all packets that comprise a fragmented SIP message are written to the pcap file if pcapdisk is used instead of an agency.
  * SIP: add support for using the Session-ID header (RFC 7329) to identify call legs that belong to the same SIP session.
  * SIP: fix bug where call legs for the same call would not be correctly assigned the same CIN if the legs were observed by different SIP worker threads.
  * Operator ID may now be configured on a per-agency basis.
  * Fix crash that can occur if an agency configuration contains legacy encryption settings.


## Version 1.1.17 -- 2026-03-20

  * Email: resolve issues with interception of email communication content when the message includes a large attachment.
  * IMAP: FETCH responses that contain multiple mail messages are now fully parsed and IRIs will be generated for each message in the response
    that has a valid sender. Previously, OpenLI would only generate an IRI for the first message.
  * Integrity check messages are now encrypted if the corresponding intercept is meant to be encrypted.
  * The hash digests for the signed hash integrity checks now calculated across the entire IntegrityCheck PDU, including the outermost sequence element.
  * Moved encryption and integrity check computation from the mediator to the collector.
  * Collector: all encoding jobs for the same LIID are now handled by the same encoder worker thread on the collector (for the purposes of maintaining consistent encryption state).
  * Encryption: fixed misinterpretation of the encryption implementation standard with regard to the scope of the byteCounter element. Encryption state is now tracked separately for IRIs and CCs within each active encrypted intercept.
  * Specification of encryption methods and keys at the agency level will no longer have any effect.
  * UDP sinks: add "nokia-l3" encapsulation type for UDP sink intercepts to support Nokia mirroring that does not include any layer 2 headers.
  * SIP: fix bug where some duplicate proxied SIP messages would not generate the expected IRI records.
  * IMAP: add configuration option to collector to enable or disable the use of ID commands to override the client and server endpoint details
    for an IMAP session.
  * IMAP: add configuration option to delay the email logon IRI for IMAP sessions to allow for an ID command that will be sent after IMAP
    authentication has completed that contains the correct client and server endpoint details for the IMAP session.
  * REST API: add x2x3listener/ endpoint to provisioner REST API to allow users to add or remove x2x3 listening sockets for a particular collector.
  * REST API: add UUID to collector objects, which now acts as an immutable collector identifier instead of the previous one which was based on the operator ID, network element ID and intercept point ID.
  * REST API: collectors/ endpoint will now include the full collector configuration as a JSON string.
  * REST API: a PUT to the collectors/ endpoint can now be used to make modifications to the SIP worker configuration for that collector.

## Version 1.1.16 -- 2026-01-12

**Note:** we strongly recommend upgrading the libtrace on your OpenLI collectors to 4.0.29 if you are capturing directly from a Linux interface (i.e. via the `ring:` capture format), as there are significant capture performance improvements introduced in this version that will improve the throughput that can be handled by your OpenLI collectors before encountering packet loss.

  * Collector: add new method for ingesting traffic that has been encapsulated in a UDP datagram by a vendor interception function.
  * Provisioner: add support for encryption keys and LIIDs that contain non-ASCII binary octets.
  * Collector: fixed bug where all CCs were being delivered to the first sequence tracking thread.
  * REST API: fixed bug where encryption key format requirements were being enforced even when payload encryption was disabled.
  * Collector: fixed bug where IRIs would be unexpectedly discarded by the forwarding thread when a static IP intercept was removed and re-added without modifying the session ID.
  * REST API: fixed bug where intercepts added without explicit payload encryption settings were not inheriting the encryption settings from the configured agency.
  * Mediator: fixed crash when an integrity check timer fires for an intercept that is no longer active.
  * Mediator: HI1 Operations messages are now encrypted if the corresponding intercept requires payload encryption.
  * SIP: fixed bug where calls would not be intercepted if the INVITE is retransmitted due to a lack of response from the recipient.
  * SIP: improved performance of worker threads by preventing REGISTER and OPTIONS responses from being subject to redirection to other workers.
  * SIP: fixed memory leak if the parser is unable to extract a valid username from a REGISTER or INVITE message.
  * Collector: improved packet processing performance by adding fast path for bypassing the full coreserver check logic if neither the source nor destination IP match any known coreserver.

## Version 1.1.15 -- 2025-10-13
  * Collector: fix buffer overflow bug in the GTP information element parsing code.
  * Collector: fix crash if the RabbitMQ server is restarted while the collector is running.
  * Mediator: enable RabbitMQ publisher confirms and some local buffering to reduce the possibility of ETSI records being lost if RabbitMQ is restarted during an active intercept.
  * Collector: enable RabbitMQ publisher confirms when using RMQ to send ETSI records to the mediator(s) to reduce the possibility of records being lost if RabbitMQ fails during or shortly after publication.
  * Mediator: fix crashes that can occur if the country code for an agency is not configured.
  * Add option to choose the timestamp format to be used in encoded ETSI PSHeaders (either microsecondTimestamp or generalizedTime).
  * Collector: fix bug where long running SIP calls would be incorrectly expired due to "inactivity".
  * Collector: fix crash if the collector is configured to operate with zero SIP worker threads.
  * REST API: fix bug where the 'lastseen' property for a mediator was being updated even when the mediator had disconnected.
  * REST API: fix bug where it was not possible to change the destination mediator for an intercept via the REST API.
  * Add ability to configure a retransmit window for agency handovers (i.e. the amount of handover data that should be retransmitted if the TCP session for that handover fails). Defaults to zero kilobytes.
  * Add configuration option to specify how many seconds to wait between connection attempts for agency handovers. Defaults to 10 seconds.
  * Add experimental support for including Integrity Check PDUs in the handover stream, as per Annex J of ETSI TS 102 232-1. By default,
    integrity checks are disabled but may be enabled on a per-agency basis.
  * Provisioner: fix crash that occurred if using the REST API to modify intercept configuration when the configuration file was not writable.
  * REST API: add information about the listening X2/X3 endpoints to the response to a 'collectors/' request.
  * REST API: collector identifiers now include the operator ID, network element ID and intercept point ID -- this replaces the previous
    identifier which contained only the collector's IP address.
  * Provisioner: fix crash when a collector reconnects to the provisioner, due to an idle timer for the previous collector instance that was remaining active even after a successful reconnection.
  * Collector: fix 100% CPU loop when a forwarding thread failed to connect to a RabbitMQ broker.
  * Payload encryption is now performed by the mediator(s) rather than by the collectors -- this change was required to support the integrity
    check feature.

## Version 1.1.14 -- 2025-08-18
  * Minor internal code changes to support building packages for Debian trixie.
  * No new features or bug fixes in this release.

## Version 1.1.13 -- 2025-06-09
  * REST API: added new endpoints for `collectors/` and `mediators/` to provide basic details on existing collectors and mediators and
    when they were last active.
  * X2/X3: a single intercept can now have multiple XIDs configured for it.
  * Provisioner: fix bug where encrypt-intercept-config option was ignored if the provisioner was run with the -K option set.
  * Provisioner: fix issue where bad encryption configuration would cause changes to the intercept configuration made via the REST API to not persist.


## Version 1.1.12 -- 2025-05-05
  * Mediator: fixed the bad optimization that was causing CC records to be delivered over HI3 in bursts, rather than streamed as they arrived.
  * Collector: fixed a similar issue where intercept records were published to the mediator in bursts.
  * Collector: add support for receiving intercepted traffic via the X2 and X3 interfaces defined in ETSI 103 221-2 -- we currently only support the SIP and RTP PDU types, but more will be supported in future releases.
  * Collector: improve handling of situations where a libtrace input encounters a fatal error.
  * SIP: fix bug where RTP streams would not be intercepted if both the source and destination IP address were the same.
  * Provisioner: add the ability to encrypt the running intercept configuration file.
  * Mediator: add rabbitmq-server as a dependency to the provided mediator systemd file.
  * Collector: fix issue where connections to a mediator are immediately terminated if inter-component connections were configured to use TLS.
  * Collector: fix (very rare) assertion failure that could trigger if a SIP message is fragmented at the IP layer.

## Version 1.1.11 -- 2025-01-19
  * SIP: fix crash when processing an INVITE where the SDP address is missing but the SDP username is present.
  * SIP: add ability to extract target usernames from `tel:` URIs.
  * RADIUS: fix memory leak when RADIUS sessions have multiple usable identities.
  * Collector: add ability to use multiple threads for SIP parsing.
  * Collector: merged capabilities of SMS threads into the new SIP parsing threads. Standalone SMS interception threads now no longer exist.
  * Collector: add configuration option to specify a coremap for an individual input.
  * Collector: improved packet processing thread performance by avoiding fragment offset calculations if the packet is clearly not a fragment.
  * Collector: improved encoding performance by pre-encoding certain members of the IPAddress structure that are likely to occur frequently.
  * Collector: improved TCP reassembly performance by replacing regular sorting of TCP segments with an in-order insertion.
  * SIP: improved SIP parsing performance by avoiding CSeq extraction from responses when there are no relevant unresponded requests.
  * Collector: improved TCP reassembly performance by automatically skipping ACKs without data.
  * Collector: fix deadlock on exit problems caused when threads exited in a bad order.
  * SIP: fix crashes when a TCP stream had to be reset due to packet loss.
  * Collector: improved packet processing performance by skipping the static IP intercept code path for IP packets in situations where there
    were no static IP intercepts configured.

## Version 1.1.10 -- 2024-11-05
  * RADIUS: Accounting Response packets no longer need to be seen by the collector; session state updates are now inferred from Accounting Requests automatically without the need to see the matching Response.
  * Collector: using multiple forwarding threads now actually behaves as expected.
  * Collector: support the use of zero GTP, SMS, or email worker threads. Having no SMS worker threads, in particular, can increase collector performance for operators who do not require SMS interception.
  * Collector: reduce CPU usage in encoder worker threads when they are idle.
  * Collector: improve performance when copying packets to distribute to other worker threads.
  * Voice: fix bug where the RTP stream might not be intercepted if there are multiple intercepts configured for the same target.
  * Mediator: fix bug where a restarted mediator using RabbitMQ would never receive intercept records from a collector.
  * SIP: fix bug where SIP sessions using TCP keepalives would not be intercepted due to errors in the TCP reassembly code.
  * SIP: fix crash caused by incorrectly freeing a packet that had been claimed by the TCP reassembler.
  * SIP: fix bug where SIP messages that do not begin at the start of the TCP payload would not be intercepted or used to update the call state.
  * SIP: assume TCP packets for a stream are lost forever if the gap between the expected sequence number and the observed packets exceeds 64KB.
  * SIP: reset the SIP and TCP reassembly state for TCP streams where a packet has been lost or the SIP parser reported an error.
  * SIP: fix bug that caused an assertion failure in find_sip_message_end() when processing a TCP SIP stream after a packet was lost.

## Version 1.1.9 -- 2024-10-02

  * RADIUS: fix crash that can occur under very rare circumstances due to a dangling user record pointer in an old unmatched request.
  * RADIUS: fix bug where CINs for all RADIUS sessions were zero.
  * Fix potential silent exit in collector if a packet cannot be copied to be sent to another thread.
  * Mobile data: move processing of GTP traffic / sessions into separate worker threads.
  * Mobile data: add (experimental) support for intercepting GTP-U traffic for sessions where the GTP-C identity matches an intercept target.
    Only applies to GTPv2 sessions -- no CC interception is performed for GTPv1 sessions (i.e UMTS-CCs).
  * Mobile data: add support for intercepting GTP-C traffic for intercept targets and encoding it as either EPS-IRIs (for GTPv2) or UMTS-IRIs
    (for GTPv1).
  * Mobile data: IP-based mobile intercepts are now encoded as EPS-CCs, instead of UMTS-CCs.
  * Mediator: allow RabbitMQ internal password to be specified using either `RMQlocalpass` OR `RMQinternalpass` config options, so
    as to match the existing documentation.
  * SIP: fix bug where RTP would not be intercepted if the SIP traffic is proxied back to the original source IP.
  * SIP: fix assertion failure when reassembling TCP SIP traffic that happens to have trailing bytes (such as an extra `\r\n` sequence).
  * SIP: fix double frees that could occur when reassembling TCP SIP traffic.
  * Removed some internally defined OID consts and replaced them with ones defined by libwandder.

## Version 1.1.8 -- 2024-08-15

  * Collector: fix crash in sync_voip thread if an invalid SIP packet is encountered.
  * Collector: add a single zero byte to the list of recognised SIP keep alives.
  * Collector: fix crash that can occur if an IP is mapped to a RADIUS session more than once.
  * Add config option to specify the country where an agency has jurisdiction, which allows us to support country-specific requirements for HI1 operations and keep alive messages.
  * Keep alive messages for NL agencies now conform to the ETSI-IP.nl requirements.
  * Use `--` instead of `NA` as the auth and delivery country code forkeep alives when we do not know the country code for the receiving agency.


## Version 1.1.7 -- 2024-07-24
From now on, we will not be automatically building `.rpm` packages for Fedora. Please contact us if this change is going to be a problem for you.

  * Collector: fix file descriptor leak caused by timers in SMS worker threads.
  * Collector: fix bug where a forwarder thread would be unable to exit if the collector is trying to shut down due to an error.
  * Collector: fix another race condition that can cause a collector to hang when it is being halted.
  * Collector: VoIP sync thread now recognises more SIP keep alive payloads (including eXoSIP keep alives) so will no longer complain
    about invalid SIP payload when these KAs are observed.
  * Collector: fix segfault that can occur if an IP data session is assigned to more than 5 IP addresses.
  * Collector: fix segfault in VoIP sync thread if the expiry timer for a completed call cannot be properly created (e.g. if we run out of
    file descriptors).

## Version 1.1.6 -- 2024-07-15
  * Fix incorrect encoding of userLocationInformation field.
  * Add support for defining port ranges for SIP and RADIUS servers, rather than having to create a config entry for each individual port number.
  * Add support for IMSI and IMEI as target identifiers for mobile data (IP) intercepts.
  * Added new parameter for IP intercepts: mobileident -- this is used to indicate whether the user identifier for a mobile data
    intercept is an MSISDN, IMEI or IMSI.
  * Add support for including SIP packets in pcapdisk output for VoIP intercepts.
  * Fix bug where mediators receiving message from a collector via RabbitMQ would be disconnected due to regular consumer timeouts.
    This in turn should resolve issues where old IRIs or CCs would be periodically retransmitted by a mediator to the LEA.
  * Fix memory errors when reassembling TCP segments in the collector libtrace threads.
  * Generate error log messages when a component (either mediator or collector) cannot publish to RabbitMQ due to the connection being
    blocked.


## Version 1.1.5 -- 2024-05-10
  * Pcap output: fix bug where files were not produced for IP intercepts using a vendor mirror ID.
  * Pcap output: fix bug where changing a running intercept to use the `pcapdisk` agency would not produce any pcap files.
  * Mediator: do not produce "pcap file opened" log messages if the file has not actually been created yet.
  * Collector: remove target identities from collector log messages
  * SMTP: add ability to match automatically forwarded email by finding the target address in a RFC822 message header. The set of headers to search for must be defined by the user in the collector configuration file using the `emailforwardingheaders` option.
  * Enable TCP keep alives on all inter-component communication sessions to avoid the sessions being timed out.
  * Collector: fix issue that meant any socket-level errors on the connection back to the provisioner were not correctly detected, and therefore the session would appear to be up but no messages would get through.
  * SIP: fix bugs in TCP reassembly code that would prevent large SIP messages from being properly reassembled.
  * SIP: add support for URLs that use the `tel:` URI.
  * RADIUS: remove assertion failure if a RADIUS session is missing a NASIdentifier AVP.
  * RADIUS: do not attempt to remove IP->session mappings that should never have existed in the first place.
  * Email: fix incorrect ETSI encoding of email recipient lists.
  * SIP: the identity that appears in the P-Preferred-Identity header can now be used for target identification (but only if `sipallowfromident` is enabled on the collector).
  * SIP: fix issues with interception failure if multiple TCP SIP sessions use the same IPs and port numbers.
  * Mediator: fix bug where duplicate CCs and IRIs could be mediated to the agency if a collector reconnects after a previous disconnection.
  * Mediator: fix memory leaks that can occur if a collector reconnects after a previous disconnection.
  * Collector: fix bug that prevented subsequent intercepts from producing CCs if an LIID is re-used.

## Version 1.1.4 -- 2024-01-25
  * Add support for intercepting SMS messages delivered via SIP (i.e. when transporting SMS using an IMS).
  * IPMMIRI: include targetLocation field if a P-Access-Network-Info field is in the SIP header and the location is provided as a
    3GPP-E-UTRAN-FDD. targetLocation is encoded as a UserLocationInformation element within an epsLocation element.
  * POP3: fix oversight preventing POP3 identities from being extracted for sessions using the AUTH command.
  * Email: fix segfault if no user identity has been found for an otherwise authenticated session.
  * IMAP/POP3: fix bug introduced in 1.1.3 that would produce duplicate IRIs when the intercept target was the sender of the email.
  * IMAP: fix bug where PLAIN AUTH credentials could be replaced with garbage if the `maskimapcreds` configuration option was disabled.
  * POP3: fix bug where `maskpop3creds` configuration option was ignored.
  * SMTP: include all recipients in email-receive IRIs, regardless of whether they are intercept targets or not.
  * IMAP: fix segfault when processing compressed IMAP messages.
  * IMAP: fix segfault when parsing an incomplete UID command.
  * IMAP: disable "unmatched reply" log messages.
  * IMAP: do not generate IRIs for FETCH commands that do not fetch mail content (e.g. fetching FLAGS ).
  * IMAP: fix bug where upload IRIs were not including the mail sender.
  * Email: fragmented IP packets are now reassembled by email workers before processing.
  * Email: fix double-free on collector exit if a default email domain had been configured.
  * Pcap output: do not generate IRIs for VoIP intercepts that are being written using the `pcapdisk` agency.
  * Pcap output: fix bug introduced in 1.1.3 that was causing IPMMCCs to not be written to the pcap files.

## Version 1.1.3 -- 2023-11-14
  * Fix poor mediator throughput caused by suboptimal RabbitMQ usage.
  * Improved performance when writing intercepts to pcap files on disk using the pcapdisk agency.
  * Fix issue where intercepted records for pcapdisk intercepts would not persist in RabbitMQ for more than 60 seconds.
  * Fix memory errors in the mediator that occur when a RabbitMQ message is larger than expected.
  * SIP: fix issue where an INVITE sent by the callee (e.g. a codec update) would prevent the following RTP from being intercepted.
  * SIP: fix issue where a target would not be correctly matched if there were additional parameters in the SIP username.
  * SIP: fix issue where RTP would not be intercepted if a 180 message was used to announce an RTP port.
  * VoIP: fix bug where an intercepted call over IPv6 would be described as IPv4 in the IRI.
  * Added support for Cisco Tap as a vendor mirroring format.
  * Fix high CPU usage by the mediator if a collector has disconnected from it.

## Version 1.1.2 -- 2023-10-11
  * Email ingestion: add support for PART_ID field and attempt to reorder received messages based on PART_ID value.
  * Email ingestion: fix segfault that can occur if an incomplete multi-part message is received by the ingestion socket.
  * Email ingestion: fix parsing failure caused by packet segmentation.
  * IMAP: fix interception failures when the COMPRESS extension is used by a session.
  * REST API: fix segfaults when using PUT to modify existing intercepts / agencies.
  * IMAP: fix bad regex that was causing problems when intercepting mail content containing unbalanced parentheses.
  * REST API: added new openliversion/ endpoint which returns the version of the provisioner software.
  * SMTP: emit all SMTP messages and replies as CCs, not just the DATA message.
  * SMTP: produce "email-receive" IRI if a recipient is an intercept target, i.e. if the email comes from an external mail provider.
  * SMTP: if present, use AUTH to derive the sender identity. Include sender validity info in IRIs.
  * SMTP: improve handling of unexpected or bogus commands, so now interception won't cease if we see a command we don't understand.
  * SIP: fix issue where RTP would not be intercepted if the "c=" field in the SDP announcement is after the first "m=" field.
  * SIP: don't crash if an authorization field has an empty username.
  * SIP: CANCEL will now correctly move an intercepted call into the end state.
  * HI1 Operations: send HI1 operations messages for intercepts with specific start and end times at the expected time, not when the intercept is configured.

## Version 1.1.1 -- 2023-07-31
  * Add ability to encrypt CC and IRI payload, as per Annex G of ETSI TS 102 232-1 (AES-192-CBC encryption only thus far).
  * Fix bug where certain intercept config changes were not always passed on to collectors if the changes occurred while the provisioner was down.
  * Fix double free bug when halting the VOIP sync thread for a collector.
  * Fix bug where a RADIUS session could produce CCs but not IRIs, if the Username AVP happened to match a target CSID.
  * Fix linking failure if the collector is built on its own.
  * Correct various problems with the IMAP parsing for FETCH replies.
  * Fix segmentation faults when the email ingestion socket receives an incomplete message.
  * Fix memory errors in the REST API when a field is assigned an empty string value.

## Version 1.1.0 -- 2023-07-05

 * Mediator now uses rabbitmq for buffering intercept records before sending them on to their respective agency.
 * Mediator now dedicates separate threads to receiving data from each collector, and separate threads to forwarding intercepts on to each agency. This will make better use of multiple cores on a mediator device.
 * Added support for email interception (as per ETSI TS 102 232-2 standard).
 * Added ability to configure intercepts (of any type) to export only IRIs, or only CCs.
 * Include target-Information field in HI1 Operation messages.
 * Fixed bug where encoded raw IP data (e.g. intercepted GTP) was missing a preceding LIID when sent to the mediator.
 * Fixed REST API bug that prevented DELETE requests from working for the coreserver endpoint.
 * Fixed bug where IPMM IRIs were using the IRI type "IRI-Report" instead of the expected "IRI-Continue".
 * Fixed bug where VoIP intercepts would not produce CCs if the corresponding SIP session included a 183 message without any RTP port or IP information in it.
 * Fixed bug where endtimes for VOIP intercepts could not be modified using the REST API.
   

## Version 1.0.15 -- 2022-06-16

 * Fix collector crash when SDP identities are shared amongst multiple Call-IDs.
 * Fix bad logic that meant `sipignoresdpo` option was ignored by the collector in certain situations.
 * Add DPDK 21.11 compatibility (via forcing libtrace 4.0.19 as a dependency)

## Version 1.0.14 -- 2022-04-20

 * Fix bug where VoIP intercepts would stop collecting media traffic if an INVITE was issued during the ongoing call.
 * SIP target usernames now support the use of a leading '*' as a wildcard (e.g. to represent different combinations of dialing codes that may precede a phone number identifier).

## Version 1.0.13 -- 2022-02-09

 * RADIUS parser now copes with situations where an assigned IP is not included in the access-Accept message.
 * SIP parser now copes with SIP URIs that are just "sip:" followed by an IP address.

## Version 1.0.12 -- 2021-11-10

 * Fixed bugs where changes to certain intercept properties (either via the REST API or through configuration reloading) were not being correctly applied when encoding subsequent ETSI records.
 * Fixed bug where the `username` property for a static IP intercept was not being encoded into the ETSI `targetUsername` field.
 * Fixed bug where digest hashes added using our helper script were not able to be authenticated by the provisioner.
 * Fixed collector crashing when processing a SIP message that spans multiple packets.

## Version 1.0.11 -- 2021-07-21

 * Improved collector encoding performance by saving and reusing previously-encoded records that have the exact same layout.
 * Also improved encoding performance at high packet rates by sending encoded records to the forwarding thread in batches.
 * Mediators will now actively avoid splitting a record across multiple send calls wherever possible -- this fixes issues where a reconnecting LEA handover (e.g. `tracepktdump`) would complain about being unable to parse the data it receives upon reconnection.
 * Fixed bug where a collector would simply stop forwarding records for an LIID on to the mediator for no apparent reason, especially when more encoder threads were being used.
 * Fixed bug where encoding jobs would be lost without being seen by the encoder thread.
 * Fixed performance-related issue where an overwhelmed mediator would never send data to its handovers.
 * Fixed crash in mediator after a handover is disconnected for failing to send a keep alive response.
 * BER encoding optimization has been removed -- it was not interoperable with some LEA software, and the new encoding performance enhancements are a better alternative anyway.
 * Fix issue where collector memory usage would be extremely high when under load.

## Version 1.0.10 -- 2021-04-26

 * Intercepts can now be configured with a start and/or end time (unix timestamp only).
 * SIP-based VOIP intercepts will now check the `P-Asserted-Identity` and `Remote-Party-ID` fields for matches against the target identities.
 * Added config option to allow the "From:" URI in a SIP packet to be used for target identification. Defaults to not allowed.
 * Added config options to adjust pcap output filenames and compression levels.
 * Fixed bug where the agencyID for an intercept could not be modified via the REST API.
 * Fixed issues where the set of active pcap intercepts was not updated when intercepts were no longer active.
 * Fixed various crashes and memory leaks when reloading the collector config file.
 * Improve performance when analysing SIP traffic while having a large number of active VOIP intercepts.

## Version 1.0.9 -- 2021-02-16

 * Reduce collector CPU usage when the forwarding thread is idle.
 * Fix HI1Operation messages that were not able to be decoded by LEAs.
 * Allow a BPF filter to be applied to any collector input.
 * Remove dependency on rsyslog -- syslog-ng can now be used instead, if desired.
 * Allow use of BER encoding for faster record encoding by the collector.


## Version 1.0.8 -- 2020-11-12

 * Fixed bugs that were causing HI1 Operations messages to not be generated under certain circumstances.
 * Fixed bugs that were causing HI1 Operations messages to have an incorrect sequence number, when generated following a reload of the intercept configuration file.

## Version 1.0.7 -- 2020-11-10

  * Mediators will now correctly emit HI1 Operations messages (via HI2) whenever an intercept is added, removed or modified by the provisioner.
  * Fixed bug where a reconnected mediator would no longer be sent any messages that are broadcast by the provisioner to the mediators (such as new or withdrawn LIID mappings).
  * The mediator and provisioner binaries that are shipped in the OpenLI packages are now run as a separate `openli` user, rather than running as `root`. The collector still runs as `root` as this is required by some packet capture methods that we support.

## Version 1.0.6 -- 2020-09-14

  * Added authentication layer to the provisioner REST API. If enabled, REST API requests must either provide a valid API key or use Digest
    Authentication to confirm that the request has been issued by an authorised party.
  * Collectors may now use rabbitmq to "buffer" encoded records before sending them to their mediator. The records will be persistently
    buffered to disk, so we are not solely relying on memory to retain records for mediators that have failed or disappeared.
  * Added RADIUS-friendly hashing option for collector input sources. This option should be used on all inputs that are going to receive
    RADIUS packets. Resolves issues with RADIUS packet ordering that required users to decrease the number of processing threads for
    their RADIUS inputs to 1.
  * Added scripts (openli-prov-authsetup.sh and openli-prov-adduser.sh) to assist in the creation and management of user credentials for the
    provisioner REST API.
  * Completely refactored mediator code to be easier to maintain. This in theory should have no impact on end users, but any code refactor
    may introduce new bugs so we want to make sure users know that we have done this.
  * Fixed bug where multiple configuration changes to an agency handover would not be applied correctly on the mediator.
  * Fixed crash when a RADIUS user has been removed but still had an outstanding request. The crash would occur if we then later saw the
    response.
  * Fixed hanging when collector processes a RADIUS packet that has been padded to the minimum frame size.
  * Fix provisioner crashes after expiring an unauthorised client that has connected to one of its listening ports.
  * Components that are not using TLS will now immediately exit after connecting to a component that is using TLS (and vice versa).

## Version 1.0.5 -- 2020-05-27

 * Added HTTPS support to the REST API -- if you are using TLS to encrypt inter-component communication in OpenLI, then you will also now need to use HTTPS (and accept the provisioner's certificate) to use the REST API to provision intercepts.
 * Added config option to disable the combining of VOIP calls with the same SDP O identifier into the same CIN, as this was a problem for some VOIP implementations.
 * Improved IPv6 address handling in the RADIUS parser by adding support for Delegated-IPv6-Prefix AVPs.
 * Fixed bug that caused erroneous "duplicate intercept" announcements.
 * Added support for RADIUS sessions which announce both an IPv4 and IPv6 address to the same user session.
 * Fixed log spamming caused by RADIUS Accounting-On messages.
 * Fixed "bad file descriptor" bug in the mediator.
 * Added ability to intercept multiple RTP streams (e.g. audio and video) from the same SIP session.
 * Fixed crashes when RADIUS messages did not have a Username field.
 * Fixed bugs in silent logoff detection when a RADIUS session has multiple identifiers (e.g. username and CS-ID).
 * Fixed slow memory leak caused by RADIUS sessions expiring.
 * Added more graceful detection and handling of OOM errors on the collector.
 * Fixed bug where a reconnecting mediator would not receive the records that the collector had buffered while it was gone.
 * Fixed bug where a second mediator running on the same host could "steal" intercepted records that were intended for another mediator.
 * Fixed handling of SSL write failures due to the socket being too busy.
 * Fixed bug where a disappearing provisioner would cause the collectors to drop all of their mediator connections, rather than continuing to intercept and forward to them.
 * Fixed hanging bug when a collector is halted.
 * Fixed small memory leaks on the collector when a provisioner disconnects and then reconnects.
 * Fixed session map corruption when a user IP session was deleted.
 * Fixed bug where a silent logoff detected for a single IP would destroy the session, even when there were other non-logged-off IPs still associated with it.

## Version 1.0.4 -- 2020-01-28

See [Upgrading to 1.0.4](https://github.com/wanduow/openli/wiki/Upgrading-to-1.0.4) if you are upgrading an existing OpenLI deployment to 1.0.4.

 * Added update socket to the provisioner, which allows new intercept configuration to be pushed to the provisioner via [a REST API](https://github.com/wanduow/openli/wiki/Intercept-Configuration-REST-API). As part of this change, any intercept-related configuration (including IP and VOIP intercepts, RADIUS core servers, SIP servers and agency details) has now been **moved into a separate configuration file**, which will be managed directly by the provisioner. Configuration changes made using the REST API will be written into this file by the provisioner as soon as they are enacted. Any intercept-related configuration remaining in the provisioner configuration file after upgrading to 1.0.4 will be **ignored**.
 * UMTS (mobile) intercepts are now supported, based on sessions established using GTP. GTP + the IP for the target's sessions must be fed into a collector, much like you would do for RADIUS + IP for a conventional IP intercept. The validity of the resulting encoded UMTS records is not yet confirmed with an LEA, so please consider this feature to still be "in beta". Feedback from both operators and LEAs on this feature would be more than welcome.
 * Allow RADIUS Calling-Station-ID AVP to be used to determine the user identity for a RADIUS stream (either in addition to or in place of the standard Username AVP).
 * Add configuration option to list "default" RADIUS usernames that should not be treated as genuine user identities (useful for operators relying on Calling-Station-ID for identity instead).
 * If an LEA is withdrawn, the mediator will now disconnect its handovers to that LEA.
 * Allow multiple concurrent RADIUS sessions for a given user (e.g. a concurrent IPv4 and IPv6 session should now each produce their own HI2 streams).
 * Allow multiple concurrent IP intercepts for the same JMirror or ALUShim session.
 * Fixed bug where starting a collector with systemd would fail if using a DPDK or DAG device as a packet source.
 * Fixed memory leaks in the collector forwarding code.
 * Fixed bug where CINs for Jmirror intercepts were inconsistent across HI2 and HI3.
 * Fixed bug where mediators were accepting client connections after they had been told to halt.
 * Fixed bug where a static IP range that was being stored by the collector could become invalid after being modified.
 * Fixed bugs that were preventing large UDP SIP messages from being correctly reassembled.
 * Improved logging of connection status between the mediator and handover clients.
 * The keep alive response timeout must now be less than or equal to the keep alive frequency.
 * Improve mediator performance by rate-limiting keep alive timer resets to one per second.
 * Fix concurrency issues on the mediator related to newly-connected handovers.
 * Fix crash when flushing a pcap output file that has not been given any packets to write yet.
 * Fix excessive logging in mediator when an LEA has been disabled or removed by the provisioner.
 * Fix bug where modifications to the configured LEA for an IP intercept would only remove the existing LEA and not add the new one.
 * Fixed assertion failure that could trigger in the mediator if a client handover failed to respond to a keepalive.
 * Prevent mediator from sending any new data to a client handover as long as there is an unanswered keepalive.
 * Do not start the keep alive response timer until after a successful `send()` of the keep alive message.

## Version 1.0.3 -- released August 16, 2019

 * Added support for translating Jmirror intercepts into ETSI-compliant output, much like we already did for ALU.
 * Added ability to encrypt inter-component communications using TLS (see [the TLS documentation](https://github.com/wanduow/openli/blob/develop/doc/TLSDoc.md) for more details).
 * Better integration with systemd (especially on Debian / Ubuntu systems).
 * Fixed bug that would allow the configuration of an IP intercept without a target identifier, leading to a failure to intercept relevant RADIUS packets.
 * Fixed bug where in-progress VOIP intercepts would no longer work if the provisioner config was reloaded.
 * Changing the configuration of an IP intercept would no longer lead to a temporary interruption in the intercept when the provisioner config is reloaded.
 * Fixed bug where ALU intercepts would capture and export ARP traffic.
 * Provisioner log messages now refer to collectors and mediators by their IP address rather than the file descriptor assigned to the socket.
 * RPMs for Centos and Fedora are now built automatically as part of the release process.


## Version 1.0.2 -- released April 10, 2019

 * Greatly improved RADIUS packet processing performance.
 * Fixed bug where IPv6 packets were failing to be intercepted.
 * Added ability to configure the collector to periodically log internal statistics (e.g. packets captured, IP sessions created/ended, etc.).
 * The OpenLI version string is now included in the LIID of keep alive messages, so LEAs can now identify the version of OpenLI that you are using (handy in cases where things aren't working because of a known bug).
 * Improved memory management of connected clients within the provisioner, which should resolve some OOM issues when there are a lot of disconnections.
 * Connection attempts made by the mediator to the provisioner are now rate-limited to one per second.

## Version 1.0.1 -- released March 25, 2019

 * Fix broken ALU shim parsing code.
 * Fix endless collector disconnects if ALU shim or username changes for an intercept without a corresponding LIID change.
 * Fix various minor memory leaks that become problematic if a component misbehaves.
 * Fix "null" mediation address bug on the provisioner.
 * Fix zeromq deadlock in collector.
 * RADIUS packets are now no longer considered candidates for an IP CC, improving performance under high RADIUS load.
 * Improve documentation of ALU translation support.

## Version 1.0.0 -- released January 4, 2019

 * Initial public release.
