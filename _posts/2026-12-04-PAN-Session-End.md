---
title: "Palo Alto Session End Reason"
date: 2026-12-04 10:00:00 -700
categories: [Palo Alto]
tags: [firewall,troubleshooting]    #TAG names should always be lowercase
---
# Understanding Palo Alto Firewall Session End Reason

A session end reason tells you why a firewall session stopped. For example, it may have timed out, been closed by a device, or been blocked by policy. It helps explain what happened to the connection beyond the log’s allow or deny action.

## Traffic Session End Reasons

The firewall records one session end reason. If multiple reasons apply, the log shows the highest-priority reason.

| Session end reason | Brief description |
| --- | --- |
| `threat` | A detected threat caused the firewall to reset, drop, or block the session. |
| `policy-deny` | A security rule denied or dropped the session. |
| **`decrypt-cert-validation`** | Decryption was blocked due to client authentication or a server certificate validation or certificate alert issue. |
| **`decrypt-unsupport-param`** | Decryption was blocked due to an unsupported protocol version, cipher, or SSH algorithm, or a related handshake error. |
| **`decrypt-error`** | Decryption was blocked due to unavailable firewall/HSM resources, another SSL error, or another fatal TLS alert. |
| `tcp-rst-from-client` | The client sent a TCP reset. |
| `tcp-rst-from-server` | The server sent a TCP reset. |
| `resources-unavailable` | The firewall dropped the session because of a system resource limit. |
| `tcp-fin` | Both hosts sent TCP FIN messages to close the connection. |
| `tcp-reuse` | A session was reused, so the firewall closed the previous session. |
| `decoder` | The protocol decoder found a new connection within the protocol and ended the previous one. |
| `aged-out` | The session timed out. |
| `unknown` | No listed reason applies, or the source log/firewall does not support session end reasons. |

Source: [Palo Alto Networks — Traffic Log Fields](https://docs.paloaltonetworks.com/ngfw/administration/monitoring/use-syslog-for-monitoring/syslog-field-descriptions/traffic-log-fields).

-eof-