# Description

A request placed behind a link header that has a valid CRC but breaks a
link-layer rule. Related to ticket 9432 ("dnp3: check link-layer rules when the
header is read").

An opendnp3 outstation discards such a header when it reads it, moves on one
octet and looks for start octets again, so it finds and executes the request
that follows. Here the request sits in the user data of the outer frame, and the
outer frame's block CRCs are valid as well, so no CRC event is raised.

The capture has four flows. Each master sends a class 0 poll, one test frame,
and a second poll.

| Flow | Master | Test frame | Wanted |
|---|---|---|---|
| 1 | 10.0.0.1 | Direct Operate as a plain frame | request seen (sid 1) |
| 2 | 10.0.1.1 | The same request inside a valid Read (link control 0xC4) | not a request (sid 2 silent) |
| 3 | 10.0.2.1 | As flow 2, outer link control 0xD4: FCV set on unconfirmed user data | request seen (sid 3) |
| 4 | 10.0.3.1 | As flow 2, outer link control 0xC5: undefined primary function code | request seen (sid 4) |

In flows 3 and 4 the outstation answers the hidden Direct Operate; the response
is in the capture. In flow 2 it does not.

# Status

On 8.0.8 the checks for flows 1 and 2 pass and the checks for flows 3 and 4
fail: flow 3 is logged as one Read to station 11, flow 4 is not logged at all.
With the change for ticket 9432 all four checks pass.

# PCAP

Recorded from an opendnp3 3.1.2 outstation (address 10, master 1) on loopback,
then rewritten as four TCP flows with scapy. The outstation's responses are the
recorded ones.
