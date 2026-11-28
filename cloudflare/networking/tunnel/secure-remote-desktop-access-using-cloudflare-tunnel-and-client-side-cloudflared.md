---
icon: windows
---

# Secure Remote Desktop Access Using Cloudflare Tunnel and Client-Side cloudflared

### 1. Introduction

Cloudflare Tunnel provides a secure way to access a Windows Server's Remote Desktop Protocol (RDP) service without exposing its RDP listening port directly to the public internet.

Using client-side `cloudflared`, administrators can connect to an RDP server through Cloudflare Access without installing the Cloudflare One Client (WARP) on the client machine.

This architecture uses:

* Cloudflare Tunnel to establish a secure outbound connection from the Windows Server to Cloudflare.
* Cloudflare Access to authenticate and authorize users.
* Client-side `cloudflared` to create a local TCP listener on the administrator's computer.
* Microsoft Remote Desktop to establish the actual RDP session.

The RDP traffic is proxied through Cloudflare Tunnel, while the administrator continues using their normal Windows Server credentials for the remote desktop session.

### 2. Architecture Overview

#### 2.1 Text-Based Network Diagram

```
                 ADMINISTRATOR
                   macOS Client
                        |
                        |
             +----------------------+
             |  cloudflared         |
             |  Client-side Proxy   |
             |  localhost:13389     |
             +----------------------+
                        |
                        |
             +----------------------+
             |  Microsoft Windows   |
             |  App (RDP Client)    |
             +----------------------+
                        |
                        |
                 Local TCP Connection
                        |
                        v
             +----------------------+
             |   Cloudflare Access  |
             |                      |
             |  Email Authentication|
             |  Access Policies     |
             +----------------------+
                        |
                        |
                        v
             +----------------------+
             |  Cloudflare Network  |
             |                      |
             |  Secure Tunnel       |
             +----------------------+
                        |
                        |
                        v
             +----------------------+
             |  Cloudflare Tunnel   |
             |  cloudflared         |
             |  Windows Server     |
             +----------------------+
                        |
                        |
                 localhost:19919
                        |
                        v
             +----------------------+
             |   Windows Server     |
             |                      |
             |   RDP Service        |
             |   TCP Port: 19919    |
             +----------------------+
```

#### 2.2 Connection Flow

1. The Windows Server runs the `cloudflared` tunnel connector.
2. The connector establishes an outbound connection to Cloudflare.
3. The administrator starts `cloudflared` on their macOS computer.
4. The administrator's local computer establishes a connection to the local RDP proxy.
5. Cloudflare Access authenticates the administrator against the configured Access application.
6. Cloudflare forwards the authorized traffic through the existing tunnel.
7. The Windows Server receives the connection on its local RDP listening port.
8. The administrator authenticates to Windows using their server credentials.

### 3. Prerequisites

Before implementing this configuration, ensure the following requirements are met.

| Component               | Requirement                        |
| ----------------------- | ---------------------------------- |
| Windows Server          | Windows Server 2016/2019/2022/2025 |
| Cloudflare Account      | Active Cloudflare account          |
| Domain                  | Domain added to Cloudflare         |
| Cloudflare Tunnel       | Created and connected              |
| Server-side cloudflared | Installed and running              |
| Client-side cloudflared | Installed on macOS or Windows      |
| RDP Service             | Enabled on Windows Server          |
| RDP Port                | TCP 19919 in this implementation   |
| Access Application      | Self-hosted application configured |
| RDP Client              | Microsoft Windows App on macOS     |

### 4. Implementation

#### Step 1: Create a Cloudflare Tunnel

Log in to the Cloudflare dashboard.

Navigate to:

**Cloudflare Zero Trust → Networks → Tunnels**

1. Select Create Tunnel.
2. Choose Cloudflared.
3. Provide a tunnel name, such as `windows-server-tunnel`.
4. Select Windows as the operating system.
5. Download and install the Cloudflare Tunnel connector.
6. Execute the installation command provided by Cloudflare.

Verify that the tunnel status is Healthy.

The Windows Server now maintains an outbound connection to Cloudflare.

#### Step 2: Configure the Published Application Route

Open the created tunnel.

Navigate to:

**Routes → Add Route → Published Application**

Configure the following values:

| Parameter    | Configuration         |
| ------------ | --------------------- |
| Hostname     | `rdp.techcloud.us.ci` |
| Service Type | RDP                   |
| Destination  | `localhost:19919`     |

Save the configuration.

The published application route directs incoming Cloudflare connections to the Windows Server's local RDP service.

Note: Use the actual RDP listening port configured on the Windows Server. The default RDP port is 3389, but this implementation uses 19919.

#### Step 3: Create a Cloudflare Access Application

Creating a tunnel route alone does not enforce user authentication.

By default, anyone on the internet who knows the published application's hostname can attempt to connect.

To restrict access, create a Cloudflare Access application.

Navigate to:

**Zero Trust → Access → Applications → Add Application → Self-hosted**

Configure:

| Parameter        | Value                      |
| ---------------- | -------------------------- |
| Application Name | Windows Server RDP         |
| Domain           | `rdp.techcloud.us.ci`      |
| Policy Name      | Allow-Authorized-RDP       |
| Action           | Allow                      |
| Include          | Authorized email addresses |

Save the application.

Additional Access policies can be configured to restrict access using approved IP addresses and geographical locations.

#### Step 4: Install cloudflared on macOS

The administrator's Mac requires the Cloudflare Tunnel client utility.

If Homebrew is installed, execute:

```
brew install cloudflared
```

Verify the installation:

```
cloudflared --version
```

#### Step 5: Establish the Client-Side RDP Connection

Open Terminal on macOS.

Execute:

```
cloudflared access rdp \
  --hostname rdp.techcloud.us.ci \
  --url rdp://localhost:13389
```

Explanation:

| Parameter         | Description                               |
| ----------------- | ----------------------------------------- |
| `access rdp`      | Starts the client-side RDP proxy          |
| `--hostname`      | Cloudflare published application hostname |
| `--url`           | Local RDP proxy listening address         |
| `localhost:13389` | Local port on the administrator's Mac     |

Keep this Terminal process running.

Important: Port 13389 is the local listening port on macOS. It is not the RDP port configured on the Windows Server.

#### Step 6: Configure Microsoft Windows App

Install Microsoft Windows App from the Mac App Store.

Open Windows App and add a new PC.

Configure:

| Parameter    | Value                   |
| ------------ | ----------------------- |
| PC Name      | `localhost:13389`       |
| User Account | Windows Server username |
| Password     | Windows Server password |

Save the connection.

Double-click the configured PC to initiate the RDP session.

The browser will prompt the administrator to authenticate through Cloudflare Access.

After successful authentication, the RDP client connects through the local cloudflared proxy to the Windows Server.

#### Step 7: Verify the RDP Connection

Perform the following checks:

**On macOS:**

```
cloudflared --version
```

Verify that the local proxy is listening:

```
lsof -iTCP:13389 -sTCP:LISTEN
```

**On Windows Server:**

Check the RDP listening port:

```
Get-NetTCPConnection -State Listen |
Where-Object {$_.LocalPort -eq 19919}
```

**On Cloudflare:**

Navigate to:

`Zero Trust → Networks → Tunnels`

Verify that the tunnel is Healthy.

Also inspect:

`Zero Trust → Logs → Access`

Review the authentication events.

### 5. Port Mapping and Traffic Flow

This implementation uses two different ports.

| Location       | Port  | Purpose                    |
| -------------- | ----- | -------------------------- |
| macOS          | 13389 | Local cloudflared listener |
| Windows Server | 19919 | Actual RDP listening port  |

The connection path is:

```
macOS Windows App
       |
       v
localhost:13389
       |
       v
cloudflared client
       |
       v
Cloudflare Access
       |
       v
Cloudflare Tunnel
       |
       v
Windows Server localhost:19919
```

### 6. Security Recommendations

For a production deployment, implement the following security controls.

#### 6.1 Cloudflare Access Policies

* Allow only authorized email addresses.
* Restrict access to approved public IP addresses where appropriate.
* Configure country-based restrictions if required.
* Use identity-provider authentication and MFA.
* Review Access authentication logs regularly.

#### 6.2 Windows Defender Firewall

After successfully testing the Cloudflare connection, restrict direct inbound access to the RDP listening port.

For example, if RDP listens on TCP 19919:

```
New-NetFirewallRule `
  -DisplayName "Block Direct Public RDP" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 19919 `
  -Action Block `
  -Profile Any
```

Important: Before applying this rule, verify your tunnel connection and ensure that your required administrative access methods remain available. Also account for any existing firewall allow rules and higher-level provider firewalls.

Cloudflare Tunnel uses an outbound connection from the server, so it does not require publicly exposed inbound RDP access.

#### 6.3 Additional Windows Security

* Enable Network Level Authentication (NLA).
* Use strong Windows administrator passwords.
* Apply Windows security updates.
* Restrict local administrator accounts.
* Monitor RDP security events.

### 7. Troubleshooting

| Problem                      | Possible area to investigate                              |
| ---------------------------- | --------------------------------------------------------- |
| Tunnel is unhealthy          | Server-side cloudflared service and outbound connectivity |
| Access application not found | Access application hostname and configuration             |
| WebSocket bad handshake      | Access application, WebSockets and application settings   |
| RDP connection refused       | Local proxy, destination port and RDP listener            |
| Authentication denied        | Access policy and authorized identity                     |
| RDP credentials rejected     | Windows username, password and NLA configuration          |

### 8. Important Operational Considerations

1. The client-side `cloudflared` process must remain running throughout the RDP session.
2. If the process stops, the local proxy becomes unavailable.
3. The Windows Server must maintain a healthy Cloudflare Tunnel connection.
4. Cloudflare Access authentication and Windows authentication are separate security layers.
5. The same Cloudflare Tunnel can be reused for other supported published applications and connection methods.

### 9. Conclusion

Cloudflare Tunnel with client-side `cloudflared` provides a secure approach to remote Windows Server administration without requiring direct public exposure of the RDP listening port.

The implementation combines outbound tunnel connectivity, identity-based access control, local TCP proxying and standard Windows authentication.

This architecture can be extended to MSSQL and other private services using appropriate Cloudflare Tunnel routing and client connection methods.

### 10. Official Documentation

* [Cloudflare – Connect to RDP with client-side cloudflared](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/rdp/rdp-cloudflared-authentication/)
* [Cloudflare – Create a remotely managed Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/)
* [Cloudflare – Download cloudflared](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/downloads/)
* [Cloudflare – Self-hosted applications](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)
