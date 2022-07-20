**NOTE: this explanation only applies to OpenLI releases up to and including 1.0.15.**

**The mediator code was re-factored in 1.1.0 and an explanation of the new architecture will be made available shortly.**

[[https://github.com/wanduow/openli/blob/master/doc/archimages/Mediator Workflow.png|alt=mediator architecture]]

### Event Loop

Key source files:
 * `src/mediator/mediator.c`
 * `src/mediator/med_epoll.c`
 * `src/mediator/mediator_coll.c` --> for managing connections from collectors
 * `src/mediator/mediator_prov.c` --> for managing the connection to the provisioner
 * `src/mediator/mediator_rmq.c` --> for receiving records via RabbitMQ

The mediator uses an event-driven approach, whereby almost all actions performed by the mediator are in response to a file descriptor event. The epoll loop at the centre of the diagram runs continuously, checking for events that the mediator must react to and responding accordingly.

Possible events include:
 * an incoming connection attempt by a collector instance
 * the arrival of instructions from the provisioner, such as descriptions of agency handovers or LIID mappings 
 * the arrival of encoded ETSI records from a connected collector or via RabbitMQ
 * a handover is available for sending ETSI records to an LEA (and there are records to send)
 * the arrival of a message from an LEA via a handover (typically, a keep-alive response)
 * the expiry of a timer indicating that we need to send a keep-alive message on a handover
 * the expiry of a timer indicating that an LEA has failed to respond to a keep-alive message
 * the expiry of a timer indicating that it is time to rotate any open pcap files
 * the expiry of a timer indicating that we need to send a heartbeat to RabbitMQ
 * the expiry of a timer indicating that we should try to reconnect to the provisioner (after the connection has failed)
 * the arrival of a signal that needs to be handled safely

### Handovers

Key source files:
 * `src/mediator/handover.c`

A handover is simply a TCP session with an LEA that is used for transmitting the ETSI-encoded records for an intercept to the requesting agency. There are two types of handovers: HI2, for sending IRIs, and HI3, for sending CCs. Each agency will require both handovers.

One requirement in the ETSI standards is that the mediator must regularly send keep-alive messages on each handover so that the LEA can confirm that the session is still up. The time between keep-alives is configurable on a per-agency basis in OpenLI, and keep-alives can also be disabled if required.

The standards also expect that agencies will send keep-alive responses back to the mediator to confirm that the reverse path is functioning as well. An OpenLI mediator can be configured to drop a handover session if a keep-alive response is not seen in a timely manner, but it is our experience that some LEA equipment may not send responses so this feature may need to be disabled for some agencies.

### LIID Mappings

Key source files:
 * `src/mediator/liidmapping.c`

### Export Buffers
Key source files:
 * `src/export_buffer.c`

### Pcap Output
Key source files:
 * `src/mediator/pcapthread.c`