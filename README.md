# Network Security Lab

A small company-style network built in VirtualBox, with one OPNsense firewall separating four zones. The goal is to limit how far an attacker can get if one machine is compromised.

**Status:** in progress. The firewall, admin workstation, and Users zone are running. Tests of the block rules are still being completed.

## Network design

```mermaid
flowchart TB
    NET[Internet] --- FW{{OPNsense firewall}}
    FW --- M[Management<br/>10.10.99.0/24]
    FW --- U[Users<br/>10.10.10.0/24]
    FW --- D[DMZ<br/>10.10.30.0/24]
    FW --- S[Servers<br/>10.10.20.0/24]
```

| Interface | Zone | Firewall address | Purpose | Machine |
|---|---|---|---|---|
| em0 | WAN | DHCP from VirtualBox NAT | Internet access | - |
| em1 | Management | 10.10.99.1/24 | Controls the firewall | Ubuntu admin workstation |
| em2 | Users | 10.10.10.1/24 | Everyday laptops | Ubuntu test laptop |
| em3 | Servers | 10.10.20.1/24 | Databases and logs | Not added yet |
| em4 | DMZ | 10.10.30.1/24 | Public-facing servers | Not added yet |

Each zone is a separate VirtualBox internal network, so traffic between zones has to pass through the firewall.

## Firewall policy for Users

Rules are checked from top to bottom, and the first match decides.

| # | Action | Destination | Port | Reason |
|---|---|---|---|---|
| 1 | Allow | This Firewall | 53 | Laptops need DNS |
| 2 | Allow | DMZ | 443 | Reach the messaging app over HTTPS |
| 3 | Block | This Firewall | any | Keep users away from the admin page on every firewall address |
| 4 | Block | 10.10.0.0/16 | any | Block all internal zones |
| 5 | Allow | any | any | Internet access |

![Users firewall rules](img/rules.png)

## Test results

| Test from the Users laptop | Expected | Result |
|---|---|---|
| Open https://example.com | Loads | Passed |
| Open https://10.10.10.1 | Blocked | Pending |
| Open https://10.10.99.1 | Blocked | Pending |
| Ping the admin workstation | Blocked | Pending |

## Problem solved: a laptop with no IP address

- **Symptom:** the test laptop was connected but had no IPv4 address.
- **Cause:** the Users interface had a name but no IP address, so the firewall could not serve DHCP there.
- **Fix:** set `10.10.10.1/24` on the interface and applied the change. The laptop then received an address.

| On the laptop | On the firewall |
|---|---|
| ![No IPv4 address](img/noip.png) | ![Blank interfaces](img/console.png) |

## Known limits

- Traffic between two machines in the same zone never reaches the firewall. Host firewalls would be needed to limit that.
- Management still uses OPNsense's default "allow any" rule, which is broader than it should be.

## Interactive rule tester

`index.html` is a self-contained page where you can pick a source, destination, and service and see which rule decides. It simulates the policy and does not connect to the lab. Download the repository and open the file in a browser to try it.

## Built with

OPNsense 26.7, VirtualBox, Ubuntu, and a Windows PC with 16 GB of RAM.
