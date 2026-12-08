# Snow Trail (Intro room)

**Topic:** Digital forensics, evidence handling, IoT containment
**Tools:** Video processor, server terminal (grep), laptop recovery tool, image rebuilder, phone camera

## The scenario

Five pieces of evidence were recovered from a breach at the office, each sent to me as an email task. The job was to process each one on the right device to recover a clue about the hacker: when the attack started, their IP address, their alias, where they were, and their machine's serial number.

## How I worked through it

**1. Repairing the CCTV footage.** The 4K surveillance video was too large for an everyday machine. I sent it to the laptop first, but a file that size needs something built for heavy processing, so the workstation was the right call. After repairing the footage I scrubbed through it to find the moment the breach started.

**2. Searching the network log.** The visitor log lives on the server, since it has to run day and night to catch every connection. I searched the log around the time from the footage. Two of the connections came from private addresses (192.168.x.x and 10.x.x.x), which only exist inside the office network. One came from a public address outside it, which made it the one to look at.

**3. Recovering the browser profile.** The damaged machine in the meeting room could not be moved, so I needed a portable computer with its own battery. I connected the laptop to it and searched the recovered files for the hacker's alias.

**4. Restoring a scrambled image.** A corrupted photo recovered from a mobile device needed rebuilding on a machine that could handle heavy processing. Once repaired, it showed a map of where the photo was taken.

**5. Scanning the QR code.** The evidence label had a QR code, so this one needed a device with a camera. Scanning it gave the serial number, but the email behind this task turned out to be from the hacker, who used it to take control of most of the office devices.

**6. Containing the IoT devices.** The last step was finding the three IoT devices in the office and disconnecting them. The key was telling IoT devices, which do one job and connect to Wi-Fi, apart from embedded devices like the clock, which do not need the network at all.

## In a real SOC

- **The attack start time anchors the investigation.** In Sentinel I would take that timestamp and pull sign-ins, device events and alerts from around it. I would also check each source's clock first, since the CCTV date and the server log date did not match here, and a skewed clock points you at the wrong logs.
- **Private and public IP ranges** are one of the quickest ways to triage a connection log. An outside address connecting at the time of a breach is worth looking at first.
- **Containment means cutting off what the attacker can still reach.** It is the same idea as isolating a compromised machine in Defender for Endpoint, so the attacker loses their foothold while the evidence is kept.

## Takeaway

Forensics is as much about handling evidence properly as finding the answer, and the last clue can still be a trap.