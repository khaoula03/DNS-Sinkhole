# 🛡️ DNS-Based Network Protection System Using BIND9 and RPZ
**Lab environment built in VirtualBox for a course at ISIMa; the VMs were deleted afterwards, so this repository keeps the documentation.**

A Linux-based DNS filtering solution designed to protect network clients against unwanted and potentially malicious domains using **BIND9**, **Response Policy Zones (RPZ)**, and automated blocklist updates.

## 📌 Project Overview

This project consists of implementing a DNS-based protection system that filters domain name resolution requests before clients can establish connections to potentially harmful or unwanted websites.

The solution uses BIND9 as its DNS server and leverages Response Policy Zones (RPZ) to apply DNS filtering policies based on a publicly available domain blocklist.

When a client requests a blocked domain, the DNS server modifies the response and directs the request to a controlled local address. An Apache2-hosted warning page provides feedback to the user.

To maintain the effectiveness of the filtering system, a script automatically downloads, converts, and integrates an updated blocklist on a weekly basis.

## 🎯 Objectives

- Implement a centralized DNS filtering system under Linux.
- Configure BIND9 as the network DNS server.
- Implement DNS-based blocking using Response Policy Zones (RPZ).
- Integrate a publicly available blocklist.
- Redirect blocked domain requests to a local warning page.
- Automate blocklist updates using Linux scheduling mechanisms.

## 🧰 Technologies and Tools

| Technology | Purpose |
|---|---|
| Ubuntu Server | Linux server environment |
| BIND9 | DNS server and domain resolution |
| RPZ | DNS-based filtering and policy enforcement |
| StevenBlack/hosts | Public domain blocklist |
| Apache2 | Hosting the warning page |
| Bash | Blocklist download and conversion automation |
| cron.weekly | Scheduling weekly updates |
| VirtualBox | Virtualized lab environment |

## 🏗️ System Architecture

The project uses a client-server architecture in which the client relies on the Linux server for DNS resolution.

```text
                 ┌─────────────────────┐
                 │     Client VM       │
                 │                     │
                 │   Web Browser       │
                 └──────────┬──────────┘
                            │
                       DNS Request
                            │
                            ▼
                 ┌─────────────────────┐
                 │    BIND9 Server     │
                 │                     │
                 │   DNS Resolution    │
                 │   RPZ Filtering     │
                 └──────────┬──────────┘
                            │
                    RPZ Policy Check
                            │
                 ┌──────────┴──────────┐
                 │                     │
                 ▼                     ▼
          Allowed Domain         Blocked Domain
                 │                     │
                 ▼                     ▼
           Normal DNS           Local IP Address
           Resolution                 │
                                      ▼
                              ┌───────────────┐
                              │    Apache2    │
                              │               │
                              │ Warning Page  │
                              └───────────────┘
```

## ⚙️ Implementation Steps

### 1. Network Configuration

- Configured two virtual network interfaces on the Linux server:
  - NAT interface for external connectivity.
  - Internal Network interface for communication with the client.
- Assigned a static IP address to the server's internal interface.
- Configured the client with a static IP address.
- Set the client's DNS server address to the Linux server's IP address.

### 2. Installation of Required Services

Installed the required packages:

```bash
sudo apt update
sudo apt install bind9 bind9-utils apache2 -y
```

### 3. BIND9 Configuration

Configured the main BIND9 configuration files:

- `/etc/bind/named.conf.local`
  - Used to declare local DNS zones, including the RPZ zone.
- `/etc/bind/named.conf.options`
  - Used to configure global DNS server parameters, including access permissions, forwarding, and response policies.

### 4. Initial DNS Sinkhole Testing

Created a manual test zone to verify the DNS blocking mechanism before implementing RPZ.

The zone used wildcard DNS records to direct matching requests to a controlled IP address.

This initial stage helped validate the DNS redirection mechanism.

### 5. RPZ Implementation

Configured a Response Policy Zone (RPZ) in BIND9.

The RPZ allows the DNS server to apply filtering policies to incoming DNS queries according to predefined rules.

The `response-policy` directive was configured in BIND9 to activate the RPZ filtering mechanism.

A dedicated RPZ zone file was created to contain the domain filtering records.

### 6. Blocklist Integration

Integrated the public [StevenBlack/hosts](https://github.com/StevenBlack/hosts) blocklist.

The list combines domains from multiple public sources, primarily covering advertising, tracking, and other unwanted domains.

The downloaded list was processed and converted into a format compatible with the RPZ zone.

The resulting records were integrated into the RPZ configuration to enable selective DNS filtering.

### 7. Warning Page Configuration

Configured Apache2 to host a local warning page.

When a blocked domain resolves to the server's local address, the browser can display the warning page over HTTP.

This provides users with visible feedback instead of simply encountering an unsuccessful connection.

### 8. Automated Weekly Updates

Implemented a Bash script responsible for:

1. Downloading the latest version of the public blocklist.
2. Processing and converting its format into RPZ-compatible DNS records.
3. Updating the RPZ zone file.
4. Applying the updated filtering configuration.

The script was placed in:

```text
/etc/cron.weekly/
```

This allows Linux to execute the update script periodically through its weekly cron mechanism.

## 🧪 Testing and Validation

The system was tested from the client machine to verify that DNS filtering worked as expected.

Tests included:

- Verifying DNS resolution through the configured DNS server.
- Testing manually defined blocked domains.
- Checking that domains included in the RPZ blocklist resolve to the configured sinkhole address.
- Accessing a blocked domain through a browser to verify the warning page.
- Verifying the integration and operation of the automated update mechanism.

## 🔐 Security Benefits

- Centralized DNS filtering for network clients.
- Blocking of domains included in the configured blocklist.
- Reduced exposure to unwanted and potentially harmful websites.
- Automated updates to incorporate newly listed domains.
- Improved user awareness through a warning page.

## ⚠️ Limitations

This solution is a DNS-layer protection mechanism and should not be considered a complete security solution.

Some limitations include:

- Clients using external DNS resolvers may bypass the filtering mechanism.
- VPNs and encrypted DNS services can potentially circumvent DNS filtering.
- Public blocklists may contain false positives or outdated entries.
- DNS filtering does not inspect website content or detect every type of attack.
- HTTPS access to the local warning page may require additional certificate and virtual-host configuration.

For these reasons, DNS filtering is best used as one layer within a broader defense-in-depth strategy.

## 🚀 Future Improvements

Possible extensions include:

- Integrating multiple threat intelligence and domain blocklist sources.
- Developing a web-based administration dashboard.
- Implementing DNS query logging and traffic analysis.
- Adding statistics and visualizations for blocked requests.
- Introducing more advanced access-control policies.
- Integrating the solution with firewall rules and intrusion detection systems.
- Improving warning page handling for HTTPS requests.

## 📚 References

- [BIND9 Documentation](https://bind9.readthedocs.io/)
- [ISC Response Policy Zones (RPZ)](https://bind9.readthedocs.io/en/latest/chapter6.html)
- [StevenBlack/hosts GitHub Repository](https://github.com/StevenBlack/hosts)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)

## 👩‍💻 Author

**Khaoula Lamine**

Master's Student in Computer Engineering – Network Systems

Project developed as part of the *Administration Avancée des Services Réseaux sous Linux* course.
