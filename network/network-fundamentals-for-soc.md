# Network Fundamentals for SOC

## IP Address (Short)

IP addresses identify devices on a network.

## Security Relevance of IP

In SOC operations, IP addresses help identify the source of activity.

Examples:

* Multiple failed logins from the same IP → Possible brute force attack
* Unknown external IP → Potential attacker

---

## MAC Address (Short)

MAC addresses are unique identifiers for devices on a local network.

## Security Relevance of MAC

* Used in internal network monitoring
* Can help identify specific devices داخل organization

---

## Ping (Short)

Ping is used to test connectivity between devices.

## Security Relevance of Ping

* Attackers use ping for reconnaissance
* Repeated ping requests may indicate scanning

---

## Private vs Public IP

Private IP:

* Used internal networks

Public IP:

* Used on the internet

## Security Relevance

* Public IP → used to track attackers
* Private IP in external logs → possible misconfiguration

---

## Example Scenario

Logs show repeated ping requests from an unknown external IP:

Possible reasons:

* Reconnaissance activity
* Network scanning

SOC Action:

* Investigate IP
* Check firewall logs
* Block if suspicious
