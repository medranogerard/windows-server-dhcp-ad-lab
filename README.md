# windows-server-dhcp-ad-lab
Home lab configuring Windows Server 2022 DHCP &amp; DNS and connecting a Windows 10 client in VMware Workstation
# Windows Server 2022 & Windows 10 DHCP/AD Lab (`CorpNet`)

Home lab configuring Windows Server 2022 DHCP & DNS (`dc01.corp.local`) and connecting a Windows 10 client in VMware Workstation over an isolated internal LAN segment.

## Network Topology & IP Addressing
* **Internal Network:** VMware LAN Segment (`CorpNet`)
* **Domain Name:** `corp.local`
* **Server (`DC01`):** `10.0.0.1` (Static IP, Active Directory, DHCP & DNS Server)
* **Client (`Win10`):** `10.0.0.10` (Assigned dynamically via DHCP)

---

## Step 1: VMware Virtual Network Configuration
Both virtual machines were configured to communicate over a private LAN segment (`CorpNet`), while the server also uses a NAT adapter for external internet access.

### Windows Server 2022 Network Settings
![Windows Server Network Config](WinServer2022-Network-Config.png)

### Windows 10 Client Network Settings
![Windows 10 Network Config](Win10-CorpNet-LAN-Segment.png)

---

## Step 2: DHCP Lease & Connectivity Verification
After configuring the DHCP scope on `DC01`, the Windows 10 client renewed its IP lease (`ipconfig /renew`) and verified connectivity to the server (`ping 10.0.0.1`).

### Client IP Renewal & Ping Test
![Windows 10 DHCP and Ping](Win10-DHCP-Ping-Success.png)

### Server DHCP Address Leases (`dc01.corp.local`)
![Server DHCP Address Leases](WinServer2022-DHCP-Address-Leases.png)
