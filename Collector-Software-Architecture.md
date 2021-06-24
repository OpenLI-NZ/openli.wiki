[[https://github.com/wanduow/openli/blob/master/doc/archimages/CollectorArchitecture.png|alt=collector architecture]]

The image on this page depicts the general architecture of the OpenLI collector software. Each small box with rounded corners (e.g. "Perpkt 1", "Forwarder", etc.) represents a thread within the collector process.

Note that, for purposes of simplifying the diagram, output from the Perpkt threads is only depicted for Perpkt 2 -- in fact, all Perpkt threads will be sending data to the Sync, Sync VOIP and Seqtracker threads. Similarly, the Sync thread has a communication channel to send IP intercepts and Known Servers to each Perpkt thread and the Sync VOIP thread does the same for RTP Intercepts.

### Perpkt threads

Key source code files:
 * `src/collector/collector.c`
 * `src/collector/collector_push_messaging.c`

Perpkt is short for "per packet" -- these threads examine every packet received via the packet capture interface and determine whether it needs to be intercepted, passed on to a Sync thread for further examination, or simply ignored.

The perpkt threads are created and managed by the [underlying libtrace library](https://github.com/LibtraceTeam/libtrace), which does the actual packet capture and distributes the captured packets to the perpkt threads on our behalf. On this diagram, libtrace is shown as managing either a DPDK or pcap interface but in fact OpenLI can be used with any capture method that is supported by libtrace, including AF_XDP, PFRING, Endace DAG, and many others.

Each perpkt thread has access to a structure containing global variables for the entire collector process (`collector_global_t`) and a structure containing local variables which are specific to that perpkt thread (`colthread_local_t`). These structures are defined in `src/collector/collector.h`, while various key sub-structures can be found in `src/collector/collector_base.h`.

Perpkt threads receive instructions from the Sync threads that tell them which packets are relevant for interception purposes. This includes the IP addresses and ports being used by RADIUS, GTP and SIP servers (so the session management traffic can be forwarded back to the Sync threads for further processing), as well as the IP addresses (and ports, in the case of RTP interception) that are known to be in use by any active intercept targets (along with key details about the intercept itself, such as LIID).

Using that information, the Perpkt thread examines each captured packet and checks:
 * if it matches a known RADIUS or GTP server -- if so, copy the packet and forward it to the Sync thread
 * if it matches a known SIP server -- if so, copy the packet and forward it to the Sync VOIP thread
 * if it matches the IP address of a known IP intercept target -- if so, copy the packet and put it in an IPCC job to be passed directly to a Seqtracker thread 
 * if it matches the IP address + port of a known VOIP session for a VOIP intercept target -- if so, copy the packet and put it in an IPMMCC job to be passed directly to a Seqtracker thread

To maximise performance, the Perpkt threads must do two things:
 1. do as little processing work as possible on each packet
 2. return the original captured packet structure back to libtrace as soon as possible, so that it can be reused to hold further incoming packets -- hence, the reason why we copy packets that we are going to forward on when normally such behaviour would be discouraged.

Any changes to the Perpkt thread code must keep those two principles in mind.

### Sync Threads
Key source code files:
 * `src/collector/collector_sync.c`
 * `src/collector/collector_sync_voip.c`
 * `src/collector/sipparsing.c`
 * `src/collector/internetaccess.c`
 * `src/collector/accessplugins/*`

The primary purpose of the Sync threads is to use the information contained with session management traffic to maintain the current state of all active user->IP sessions and VOIP calls, and update the Perpkt threads whenever a change in session/call state is observed for an intercept target.

There are two Sync threads used by an OpenLI collector: the IP sync thread which handles user->IP session mappings, and the VOIP sync thread which tracks VOIP calls.

In a conventional deployment, OpenLI uses RADIUS protocol traffic to track IP session state for all users (even those that are not currently subject to an intercept -- this is to ensure that we are prepared in the event that a user **does** become an intercept target later on). For mobile data intercepts, the GTP protocol serves the same purpose. The specific code for parsing these protocols and tracking session state for each user can be found in the `src/collector/accessplugins/` directory. A modular system is used here to allow for relatively easy extension to support other session management protocols that may be required in the future (e.g. DIAMETER, DHCP, etc.).

Any changes in session state for a user that is an active intercept target (such as being assigned a new address, or the user's session ending) will be communicated to each Perpkt thread immediately so that the threads can start (or stop) intercepting traffic using the corresponding IP address(es). The specifics on how session state is derived using each protocol are too complex to explain here -- these will receive their own documentation pages at some point.

The VOIP sync thread performs a similar role for tracking active VOIP calls, using SIP traffic to identify calls that are made by or to an active intercept target, and then extracting the IP addresses and ports for the corresponding RTP traffic from the SDP content within those SIP packets. The IP addresses and ports are then sent to each Perpkt thread so that they can intercept any RTP traffic for the ongoing call. Once the call ends (as seen in the SIP signalling), the Perpkt threads are told to cease interception of that RTP stream. Unlike IP sessions, SIP sessions for users that are not currently active intercept targets are ignored.

Both Sync threads also perform the task of identifying when IRIs should be generated for an active intercept and creating IRI jobs to be passed on to the Seqtracker thread. Note that there are many situations where an IRI must be generated that does not directly impact the session state (and therefore won't require a corresponding update being sent to the Perpkt threads). One example is a RADIUS Accounting-Update for an intercept target: the Sync thread must generate an IRI-Report message for that intercept whenever it sees one of these messages, but since there is no change to the IP assigned to the user then there is no need to inform the Perpkt threads about it.

The Sync IP thread also has another role -- it receives the interception instructions from the OpenLI provisioner as the intercept configuration changes. Information about new or removed IP intercepts is retained within the Sync IP thread and used to determine which existing IP sessions need to be intercepted by the Perpkt threads. If a new intercept is added and that user already has an active session, then the session IP(s) are immediately passed on to the Perpkt threads for interception. If an intercept is removed, then that will trigger a message to each Perpkt thread to cease interception on any IPs assigned to that user. Interception instructions for VOIP intercepts are passed on to the Sync VOIP thread via a dedicated messaging channel, and the Sync VOIP thread will use those messages to update its own view of which calls need to be intercepted. Any intercepts that are withdrawn while a VOIP call is ongoing will also result in an update from the Sync VOIP thread to the Perpkt threads to cease interception of that call.

The other key information that is received by the Sync IP thread from the provisioner is the IP addresses and ports that are being used by RADIUS, GTP and SIP servers (i.e. how to identify traffic that needs to be forwarded to the Sync threads). Any changes to this list of "known" servers are immediately forwarded on to the Perpkt threads so they can siphon off that traffic correctly.
  
Obviously the two Sync threads may potentially become a bottleneck if they have to handle significant quantities of session management traffic and/or are inefficient in how they process that traffic and maintain session state. In practice, this hasn't been observed as a problem (yet), but we should try to stress test this at some point to identify potential optimisations and figure out what our likely maximum throughput is.


### Seqtracker Threads
Key source code files:
 * `src/collector/collector_seqtracker.c`

The ETSI standards require that all intercepted records include a sequence number for the purposes of detecting records that have been lost in transit from the collection point to the receiving agency. The rules for sequence numbering can be summarised as:

 * Sequence numbers must strictly increment, starting at zero and increasing by one for each subsequent record.
 * Separate sequencing must be used for IRIs and CCs; i.e. the first IRI must have sequence number 0 and the first CC will also have sequence number 0.
 * Each distinct intercepted IP session or call will use its own independent numbering sequence, even if those sessions/calls are part of the same intercept (i.e. the sequence numbers will reset to 0 when the target changes IP address or when a new VOIP call begins). Specifically in ETSI parlance, sequencing is distinct for each observed LIID + CIN combination.

Because packets for a given interception may be spread across multiple Perpkt threads, OpenLI needs a central point at which intercepted packets can be assigned an appropriate sequence number that follows the above rules. This is the purpose of the Seqtracker thread -- to remember which sequence number was last assigned to an IRI and CC for any given intercepted call or IP session and then assign the correct sequence number to each incoming IRI and CC job before passing it on to be encoded into a valid ETSI record.

While this job is a relatively low workload for each intercepted packet, it is still an obvious potential bottleneck. In theory, adding multiple Seqtracker threads to spread the load would be possible but we would need to ensure that packets for the same intercept all end up reaching a consistent Seqtracker thread. 


### Encoder Threads
Key source code files:
 * `src/collector/encoder_worker.c`
 * `src/etsili_core.c`
 * `src/collector/ipcc.c`
 * `src/collector/ipiri.c`
 * `src/collector/ipmmcc.c`
 * `src/collector/ipmmiri.c`
 * `src/collector/umtscc.c`
 * `src/collector/umtsiri.c`


### Forwarder Threads
Key source code files:
 * `src/collector/collector_forwarder.c`
 * `src/export_buffer.c`


### Extra Information
