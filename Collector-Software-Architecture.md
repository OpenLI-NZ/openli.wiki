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

### Seqtracker Threads
Key source code files:
 * `src/collector/collector_seqtracker.c`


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
