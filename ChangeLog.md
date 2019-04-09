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
