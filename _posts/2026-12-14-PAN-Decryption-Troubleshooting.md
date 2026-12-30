---
title: "Palo Alto Decryption Troubleshooting"
date: 2026-12-04 10:00:00 -700
categories: [Palo Alto]
tags: [firewall,troubleshooting, ai]    #TAG names should always be lowercase
---
# SSL Forward Proxy troubleshooting on Palo Alto Networks firewalls

Use this guide when an outbound TLS connection fails or when traffic that should be decrypted stays encrypted. SSL Forward Proxy creates two TLS connections. One connects the client to the firewall. The other connects the firewall to the destination server. [How SSL Forward Proxy works][forward]

This post was generated with the help of AI.

## Find the affected session

1. Reproduce the issue with a new connection. Record the time and time zone, firewall, source IP, destination hostname and IP, destination port, and client error. Compare with a working device or browser. If the issue affects several sites or applications, use the [ACC SSL Activity tab][investigate] to identify the scope.
2. Go to **Monitor > Logs > Traffic**. Check the Security rule, action, **Decrypted** flag, and **Session End Reason**. If the Security policy denied the session, check that rule first. [How to confirm decryption][verify]
3. Go to **Monitor > Logs > Decryption** on the firewall that handled the connection. Find the same session by time and IP addresses. Check the Decryption rule, **Error Index**, **Error**, and available TLS and certificate details. Check which of the two TLS connections failed. [Decryption log details][monitor]
4. If there is no matching Decryption log, check the rule's logging settings. Successful handshakes require logging to be enabled on the rule. Check **Monitor > Logs > URL Filtering** for web traffic that URL Filtering blocked during the handshake. [Configure decryption logging][logging]

## PAN-OS log filter examples

Paste one filter into the specified log view. Set the time range around the test and replace the example IP with the client IP you see in the log.

### Traffic logs

**Find sessions that ended with a decryption error for one client.**

```text
(addr.src in 192.0.2.10) and ((session_end_reason eq decrypt-cert-validation) or (session_end_reason eq decrypt-unsupport-param) or (session_end_reason eq decrypt-error))
```

**Confirm that the firewall decrypted traffic from one client.**

```text
(addr.src in 192.0.2.10) and (flags has proxy)
```

**Find allowed sessions classified as SSL that stayed encrypted.** Check the Decryption rule and exclusions to find out why. This filter covers sessions with the `ssl` App-ID.

```text
(addr.src in 192.0.2.10) and (action eq allow) and (not flags has proxy) and (app eq ssl)
```

[Traffic log fields][traffic] · [Test decryption][test-filters]

### Decryption logs

**Find certificate errors.** Open the matching log entry and read the **Error** field.

```text
(err_index eq Certificate)
```

**Find TLS version errors.** Use the **Error** field to check whether the mismatch involves the server or the Decryption profile.

```text
(err_index eq Version)
```

[Decryption error reference][errors] · [Troubleshoot TLS version errors][version-filters]

## Identify the cause

| Symptom or session end reason | What to check |
| --- | --- |
| `decrypt-cert-validation` | Check the server certificate chain, expiration, issuer trust, and revocation status. If the log shows a revocation check timeout, verify that the firewall can reach the certificate status service. Check whether the server requires a client certificate (mutual TLS). [Decryption error reference][errors] |
| `decrypt-unsupport-param` | Compare the TLS versions and cipher suites supported by the client and server with those allowed by the active Decryption profile. Update the endpoint or server if it requires legacy settings. [TLS and cipher troubleshooting][troubleshoot] |
| `decrypt-error` | Read the specific Decryption log error. This reason can indicate a TLS failure, insufficient firewall resources, or an unavailable hardware security module (HSM). [Decryption error reference][errors] |
| Browser shows a certificate warning across several sites | View the certificate issuer on an affected device. If the firewall presents a certificate signed by Forward Trust, verify that the client trusts the correct enterprise root CA. If the issue started after a CA rotation, compare the new CA chain on the firewall and affected clients. [Forward Proxy certificate setup][forward-setup] |
| One site shows a Forward Untrust certificate | Check why the firewall does not trust the destination certificate. Look for an expired certificate, a missing intermediate, or an untrusted root. Keep the Forward Untrust CA out of endpoint trust stores. [Repair an incomplete certificate chain][chain] |
| Browser works but a native app fails | Compare tests to the same hostname from the same device. Check whether the app uses its own trust store, pins the server certificate, or connects to another hostname that requires a client certificate. Confirm app requirements with the vendor before requesting an exception. [Technical exclusions][technical] |
| Connection succeeds but stays encrypted | Check the first matching rule under **Policies > Decryption**, including any **No Decrypt** rules. Check the SSL Decryption Exclusion list and local exclusion cache. If the session uses QUIC (HTTP/3), verify that the firewall's PAN-OS version and configuration support HTTP/3 decryption. [Decryption rules][rules] · [Decryption exclusions and QUIC][exclusions] · [Local exclusion cache][cache] |

## Fix and verify

Correct the certificate, client, server, or rule that caused the failure. If an app cannot work with decryption, use the narrowest approved exception. Record the affected hostname, reason, owner, and review date. [Technical exclusions][technical] · [Policy-based exclusions][policy]

Repeat the original action from the affected client with a new connection. Confirm that the application works and that the **Decrypted** flag matches the intended policy. If the issue continues, retain the Traffic and Decryption log entries, session ID, firewall name, PAN-OS version, and recent changes for escalation. [Traffic log field reference][traffic] · [Palo Alto SSL decryption knowledge base][kb]

[investigate]: https://docs.paloaltonetworks.com/network-security/decryption/administration/troubleshooting-decryption/investigate-decryption-failures
[verify]: https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000ClboCAC
[monitor]: https://docs.paloaltonetworks.com/network-security/decryption/administration/monitoring-decryption/decryption-monitoring-tools
[logging]: https://docs.paloaltonetworks.com/network-security/decryption/administration/monitoring-decryption/configure-decryption-logging
[errors]: https://docs.paloaltonetworks.com/network-security/decryption/administration/monitoring-decryption/decryption-log-errors
[troubleshoot]: https://docs.paloaltonetworks.com/network-security/decryption/administration/troubleshooting-decryption
[forward]: https://docs.paloaltonetworks.com/network-security/decryption/administration/decryption-overview/ssl-forward-proxy
[forward-setup]: https://docs.paloaltonetworks.com/network-security/decryption/administration/enabling-decryption/configure-ssl-forward-proxy
[chain]: https://docs.paloaltonetworks.com/network-security/decryption/administration/troubleshooting-decryption/repair-incomplete-certificate-chains
[rules]: https://docs.paloaltonetworks.com/network-security/decryption/administration/enabling-decryption/create-decryption-policy-rule
[exclusions]: https://docs.paloaltonetworks.com/network-security/decryption/administration/decryption-exclusions
[cache]: https://docs.paloaltonetworks.com/network-security/decryption/administration/decryption-exclusions/local-ssl-decryption-exclusion-cache
[technical]: https://docs.paloaltonetworks.com/network-security/decryption/administration/decryption-exclusions/exclude-server-from-decryption-for-technical-reasons
[policy]: https://docs.paloaltonetworks.com/network-security/decryption/administration/decryption-exclusions/create-policy-based-decryption-exclusions
[traffic]: https://docs.paloaltonetworks.com/ngfw/administration/monitoring/use-syslog-for-monitoring/syslog-field-descriptions/traffic-log-fields
[kb]: https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000ClgHCAS
[test-filters]: https://docs.paloaltonetworks.com/network-security/decryption/administration/enabling-decryption/test-decryption
[version-filters]: https://docs.paloaltonetworks.com/network-security/decryption/administration/troubleshooting-decryption/troubleshoot-version-errors
