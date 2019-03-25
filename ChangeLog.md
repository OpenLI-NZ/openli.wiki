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
