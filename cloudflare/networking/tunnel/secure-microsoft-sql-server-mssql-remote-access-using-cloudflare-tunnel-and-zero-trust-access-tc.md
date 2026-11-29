---
icon: database
---

# Secure Microsoft SQL Server (MSSQL) Remote Access Using Cloudflare Tunnel and Zero Trust Access – TC

This article follows the same architecture and documentation approach as the previous Cloudflare RDP article, but focuses on securing Microsoft SQL Server remote connectivity over **TCP port 1433**.

The objective is to allow authorized database administrators and applications to connect remotely to MSSQL without exposing port 1433 directly to the public internet.

The architecture uses:

* Cloudflare Tunnel (`cloudflared`) for outbound connectivity.
* Cloudflare Zero Trust Access for authentication and access policies.
* Microsoft SQL Server running on Windows Server.
* Client-side `cloudflared` to establish a local TCP proxy.
* IP, country, email identity, and other Access policy conditions to restrict access.

### **1. Introduction**

Microsoft SQL Server commonly uses TCP port **1433** for client connectivity. Administrators, developers, and applications use this port to connect to SQL Server instances for database management, queries, backups, and application operations.

Traditionally, remote database connectivity is provided by exposing port 1433 through a public IP address and allowing connections through firewall rules.

However, directly exposing SQL Server to the internet introduces several security risks:

* Automated port scanning and brute-force attempts.
* Unauthorized login attempts against SQL accounts.
* Potential exploitation of SQL Server vulnerabilities.
* Unrestricted access attempts from unknown IP addresses.
* Increased attack surface on production infrastructure.

Cloudflare Tunnel and Zero Trust Access provide an alternative approach.

Instead of exposing port 1433 publicly, the Windows Server establishes an outbound connection to Cloudflare. Authorized users authenticate through Cloudflare Access and establish a local TCP connection using `cloudflared`.

### **2. Proposed architecture**

#### **Architecture overview**

| Component         | Configuration                       |
| ----------------- | ----------------------------------- |
| Database server   | Windows Server                      |
| Database platform | Microsoft SQL Server                |
| SQL Server port   | TCP 1433                            |
| Public hostname   | `sql.example.com`                   |
| Connectivity      | Cloudflare Tunnel                   |
| Authentication    | Cloudflare Access                   |
| Client utility    | cloudflared                         |
| Client local port | 11433                               |
| Database client   | SQL Server Management Studio (SSMS) |

#### **Traffic flow**

```
       Remote Administrator
          (Mac / Windows)
                 |
                 |
       cloudflared access tcp
       localhost:11433
                 |
                 v
        Cloudflare Access
        Authentication
        Identity / IP Policy
                 |
                 v
          Cloudflare Edge
                 |
                 |
          Cloudflare Tunnel
          (Outbound Connection)
                 |
                 v
        Windows Server
        cloudflared Service
                 |
                 v
       Microsoft SQL Server
              TCP 1433
```

The important difference is that SQL Server does not need to accept direct public internet connections.

### **3. How the architecture works**

The solution consists of three major components.

**A. Cloudflare Tunnel – Server Side**

The Windows Server runs `cloudflared`, which maintains an outbound connection to Cloudflare.

Cloudflare routes incoming authorized connections through this tunnel to the SQL Server service.

**B. Cloudflare Access – Authentication Layer**

Cloudflare Access acts as the authentication gateway.

Before allowing a user to establish a connection, it evaluates configured policies such as:

* Authorized email addresses.
* Email domain restrictions.
* Country-based restrictions.
* Source IP restrictions.
* Identity provider authentication.

**C. Client-side cloudflared – Database Connectivity**

The administrator installs `cloudflared` on their local computer and starts a TCP proxy.

The database client connects to the local proxy rather than directly connecting to the public SQL Server hostname.

This allows existing SQL management tools such as SSMS to connect without requiring a public SQL Server endpoint.

### **4. Implementation guide**

#### **Step 1: Prepare Microsoft SQL Server**

On the Windows Server hosting MSSQL, verify that TCP/IP connectivity is enabled.

1. Open SQL Server Configuration Manager.
2. Navigate to SQL Server Network Configuration.
3. Select Protocols for the SQL Server instance.
4. Enable TCP/IP.
5. Open TCP/IP Properties.
6. Navigate to the IP Addresses tab.
7. Under IPAll, configure the TCP Port.

For this example:

| Setting           | Value |
| ----------------- | ----- |
| TCP Dynamic Ports | Empty |
| TCP Port          | 1433  |

Restart the SQL Server service after making the changes.

Verify that SQL Server is listening:

```
Get-NetTCPConnection -LocalPort 1433 -State Listen
```

Alternatively:

```
netstat -ano | findstr :1433
```

Note: These instructions assume a default SQL Server instance or an instance explicitly configured to use static TCP port 1433.

#### **Step 2: Configure Cloudflare Tunnel**

Log in to the Cloudflare dashboard.

1. Navigate to **Networking → Tunnels**.
2. Select your existing Cloudflare Tunnel.
3. Open the Routes section.
4. Select Add route.
5. Choose Published application.

Configure the application as follows:

| Parameter    | Configuration          |
| ------------ | ---------------------- |
| Hostname     | `sql.example.com`      |
| Service Type | TCP                    |
| Service URL  | `tcp://localhost:1433` |

If SQL Server is installed on a different server, use its private IP address instead:

```
tcp://192.168.1.100:1433
```

Save the route.

The example assumes cloudflared can reach SQL Server on localhost. Replace the address if the database is hosted separately.

Cloudflare Tunnel will now route TCP traffic for the configured hostname to the database service.

Cloudflare Docs+1

#### **Step 3: Configure Cloudflare Access**

The tunnel provides connectivity, but authentication and authorization must be configured separately.

Navigate to:

**Zero Trust → Access controls → Applications**

1. Select Add an application.
2. Choose Self-hosted.
3. Enter the application details.

| Parameter          | Value               |
| ------------------ | ------------------- |
| Application Name   | MSSQL Remote Access |
| Application Domain | `sql.example.com`   |
| Application Type   | Self-hosted         |

Create an Access policy.

Example policy:

Allow policy

| Policy field | Example                                   |
| ------------ | ----------------------------------------- |
| Action       | Allow                                     |
| Include      | Specific email addresses                  |
| Email        | `admin@example.com`                       |
| Require      | Approved identity / additional conditions |

You can also configure IP and country restrictions according to your organization's requirements.

For example, only allow database administrators from approved locations and approved source IP addresses.

**Important:** Create and verify the Access application before making the hostname available. A tunnel route alone does not enforce your intended user-access policy.

Cloudflare One docs+1

#### **Step 4: Configure Windows Firewall**

The SQL Server port should not be accessible directly from the public internet.

If `cloudflared` and SQL Server are running on the same Windows Server, the service can communicate over loopback.

If they are running on separate machines, allow TCP 1433 only from the private IP address of the machine running `cloudflared`.

Example PowerShell rule for a separate tunnel host:

```
New-NetFirewallRule `
  -DisplayName "Allow MSSQL from Cloudflare Tunnel Host" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 1433 `
  -RemoteAddress 192.168.1.50 `
  -Action Allow
```

Replace `192.168.1.50` with the actual private IP of the tunnel host.

Also review existing firewall rules and remove unnecessary broad inbound access to port 1433.

Do not expose TCP 1433 through a public NAT or router port-forwarding rule.

#### **Step 5: Configure the client machine**

Install `cloudflared` on the administrator's Mac or Windows computer.

The client does not need to install the Cloudflare One Client for this particular client-side TCP proxy method.

Open Terminal or Command Prompt and execute:

```
cloudflared access tcp \
  --hostname sql.example.com \
  --url localhost:11433
```

This establishes a local TCP listener on port 11433.

When the connection starts, Cloudflare Access will prompt the administrator to authenticate through the configured identity provider.

After successful authentication, the local proxy forwards traffic through Cloudflare to the SQL Server.

**Connection mapping:**

| Location                 | Port                        |
| ------------------------ | --------------------------- |
| Administrator's computer | 11433                       |
| Cloudflare Tunnel        | Encrypted tunnel connection |
| SQL Server               | 1433                        |

#### **Step 6: Connect using SQL Server Management Studio**

Once the client-side proxy is running, open SQL Server Management Studio.

Configure the connection:

| Field          | Value                                                                                |
| -------------- | ------------------------------------------------------------------------------------ |
| Server Type    | Database Engine                                                                      |
| Server Name    | `127.0.0.1,11433`                                                                    |
| Authentication | SQL Server Authentication or Windows Authentication, as supported by the environment |
| Login          | Your authorized SQL login                                                            |
| Password       | Your SQL Server password                                                             |

Select Connect.

The connection will follow this path:

```
SSMS
 |
 | 127.0.0.1,11433
 |
cloudflared client
 |
Cloudflare Access
 |
Cloudflare Tunnel
 |
cloudflared server
 |
SQL Server TCP 1433
```

Your SQL Server remains accessible to authorized administrators without requiring a direct public connection to port 1433.

Cloudflare One docs+1

### **5. Benefits of this architecture**

| Security feature          | Benefit                                            |
| ------------------------- | -------------------------------------------------- |
| No public SQL port        | Reduces direct exposure of MSSQL                   |
| Zero Trust authentication | Verifies users before access                       |
| Email-based policies      | Restricts database access to approved users        |
| IP restrictions           | Limits access to approved networks                 |
| Country restrictions      | Adds geographic access control                     |
| Outbound Tunnel           | No inbound tunnel port needs to be opened          |
| Centralized policies      | Manage access from Cloudflare                      |
| Access logs               | Helps investigate authentication and access events |

### **6. Important security considerations**

Cloudflare Access is an additional security layer, not a replacement for SQL Server authentication.

I recommend retaining the following controls:

1. Keep SQL Server authentication enabled only as required.
2. Use strong, unique SQL credentials.
3. Avoid using the `sa` account for routine administration.
4. Apply least-privilege database permissions.
5. Keep SQL Server patched.
6. Restrict inbound TCP 1433 at the Windows Firewall.
7. Use SQL Server TLS encryption with a properly validated certificate.
8. Monitor SQL Server authentication failures and Cloudflare Access logs.
9. Do not share client-side `cloudflared` authentication sessions.

**Important limitation – Long-lived database sessions**

Cloudflare's arbitrary TCP Access method streams TCP over a WebSocket connection. Cloudflare recommends Client-to-Tunnel for long-lived connections.

SQL Server Management Studio sessions, application connection pools, and long-running queries can maintain persistent TCP connections. Therefore, validate session duration, reconnect behavior, query execution, and connection stability before using this design for production database workloads.

For sustained production database connectivity, evaluate Cloudflare's private-network / Client-to-Tunnel architecture as well.

Cloudflare Docs+2

### **7. Troubleshooting**

| Issue                          | Possible cause                         | Recommended action                                       |
| ------------------------------ | -------------------------------------- | -------------------------------------------------------- |
| Access authentication fails    | Incorrect Access policy                | Verify email and identity-provider configuration         |
| Connection refused             | SQL Server is not listening            | Verify TCP/IP and port 1433                              |
| Local proxy cannot start       | Port 11433 already occupied            | Select another unused local port                         |
| SQL connection timeout         | Tunnel or network connectivity issue   | Check tunnel status and server connectivity              |
| Login failed for user          | Invalid SQL credentials or permissions | Verify SQL authentication and database permissions       |
| Connection drops               | Long-lived TCP/WebSocket limitations   | Test session stability and evaluate Client-to-Tunnel     |
| Cannot reach remote SQL Server | Firewall restriction                   | Verify connectivity from the tunnel host to the database |

Useful diagnostic commands:

**On the SQL Server:**

```
Test-NetConnection localhost -Port 1433
```

**On the tunnel host (if separate):**

```
Test-NetConnection 192.168.1.100 -Port 1433
```

**On the client machine:**

```
cloudflared access tcp --hostname sql.example.com --url localhost:11433
```

**Check local proxy listener:**

```
netstat -an | grep 11433
```

### **8. Combined architecture: IIS + RDP + MSSQL**

One of the major advantages of this design is that multiple services can operate through a single Cloudflare Tunnel, with separate hostnames and Access policies.

For example, consider a Windows Server hosting IIS, Microsoft SQL Server, and Remote Desktop Services.

| Service        | Hostname          | Port   | Access            |
| -------------- | ----------------- | ------ | ----------------- |
| IIS Website    | `www.example.com` | 80/443 | Public            |
| Remote Desktop | `rdp.example.com` | 3389   | Cloudflare Access |
| MSSQL Database | `sql.example.com` | 1433   | Cloudflare Access |

Each service has a separate hostname and its own access policy.

This means:

* Website visitors can access the IIS website globally.
* Only approved administrators can access RDP.
* Only authorized database administrators can connect to MSSQL.
* Database and RDP access can have different identity and IP restrictions.
* All three services can use the same Cloudflare Tunnel infrastructure.

The RDP and MSSQL connections use client-side `cloudflared` in this architecture, whereas the public website is accessed through a browser.

### **9. Final thoughts**

Securing database connectivity should be an important part of infrastructure security, particularly when managing production Windows Servers and SQL Server environments.

Traditionally, administrators have relied on public IP addresses, firewall allowlists, and port forwarding to provide remote database access.

Cloudflare Tunnel combined with Zero Trust Access offers another approach by introducing identity-based access controls without requiring direct inbound exposure of the database server.

This architecture can help organizations reduce their external attack surface, centralize access management, and introduce stronger authentication controls for remote database administration.

However, production deployment should include proper testing of persistent SQL connections, TLS encryption, database authentication, and firewall restrictions.

### **10. Official Cloudflare documentation**

1. [Cloudflare – Arbitrary TCP](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/cloudflared-authentication/arbitrary-tcp/?utm_source=chatgpt.com).
2. [Cloudflare – Tunnel Routing and Supported Protocols](https://developers.cloudflare.com/tunnel/concepts/routing/?utm_source=chatgpt.com).
3. [Cloudflare – Tunnel Fundamentals](https://developers.cloudflare.com/tunnel/concepts/?utm_source=chatgpt.com).
4. [Cloudflare – Secure a Private IP or Hostname](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/self-hosted-private-app/?utm_source=chatgpt.com).
