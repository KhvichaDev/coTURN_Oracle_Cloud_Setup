# coTURN Media Relay Server: Step-by-Step Setup Guide on Oracle Cloud

This guide provides a comprehensive, step-by-step walkthrough to deploy and configure a private coTURN server for WebRTC audio/video calls on a free-tier Oracle Cloud Infrastructure (OCI) Ubuntu VPS. This setup is fully framework-agnostic and will work with any WebRTC client (Web, Mobile, Desktop, Unity, etc.).

---

## Prerequisite: Account Activation
1. **Oracle Cloud Sign-up**: Register for a free-tier Oracle Cloud account.
2. **Wait for Activation Banner**: Immediately after registration, a green banner appears at the top of the home page: *“Your account is currently setting up...”*
   - > [!IMPORTANT]
     > Do **NOT** attempt to create any networks or servers while this banner is visible. If you do, Oracle will block the creation of public IP addresses and disable network controls.
   - **Wait until the green banner disappears completely** (usually takes 10–20 minutes) before proceeding to Step 1.

---

## Step 1: Create the Virtual Cloud Network (VCN Wizard)
Once the account is fully active, create your network:
1. In the **Build** section on the Home page, click **Networking: Set up a network with a wizard**.
2. Choose **Create VCN with Internet Connectivity** and click **Start VCN Wizard**.
3. Leave all default CIDR blocks and naming fields as they are and click **Next**.
4. Click **Create** at the bottom right.
5. Your Virtual Cloud Network (VCN) and Public Subnet are successfully created.

---

## Step 2: Create and Launch the Ubuntu VM (Compute Instance)
1. Go to **Compute** -> **Instances** -> click **Create instance**.
2. **Image selection**: Click **Edit** next to Image and Shape, select **Canonical Ubuntu** -> version **24.04** (Shape: *VM.Standard.E2.1.Micro*).
3. **Primary Network Settings**:
   - Check **Select existing virtual cloud network** -> select your wizard-created VCN.
   - Check **Select existing subnet** -> select your public subnet.
   - Toggle **Automatically assign public IPv4 address** to **ON** (so it turns blue/green).
4. **Add SSH keys**:
   - > [!TIP]
     > Click **Download private key** (saves `.key` file) and optionally **Download public key** (saves `.pub` file) to your computer. Keep these files secure in your Downloads folder.
5. Click **Create** at the bottom.
6. Wait 1 minute for the status badge to turn green (**Running**).
7. Copy the **Public IP Address** and the **Private IP Address** of your running instance.

---

## Step 3: Open OCI Network Security Ports (Security List)
OCI blocks all ports except 22 by default.
1. Go to **Networking** -> **Virtual Cloud Networks** -> click on your newly created VCN.
2. Under **Subnets** (in the horizontal tab), click on your public subnet.
3. Under the **Security Lists** table, click on the **Default Security List** for your VCN.
4. Click **Add Ingress Rules** and add these **3 separate rules** (do **NOT** use commas, as OCI does not support them):

### Rule 1 (TCP):
* **Source CIDR**: `0.0.0.0/0`
* **IP Protocol**: `TCP`
* **Destination Port Range**: `3478-5349`
* **Description**: `coTURN TCP Range`

### Rule 2 (UDP):
* **Source CIDR**: `0.0.0.0/0`
* **IP Protocol**: `UDP`
* **Destination Port Range**: `3478-5349`
* **Description**: `coTURN UDP Range`

### Rule 3 (UDP Media):
* **Source CIDR**: `0.0.0.0/0`
* **IP Protocol**: `UDP`
* **Destination Port Range**: `49152-65535`
* **Description**: `coTURN UDP Media`

*Click **Add Ingress Rules** to save.*

---

## Step 4: Connect via SSH
Open PowerShell (on Windows) or Terminal (on Mac/Linux) and execute:
```powershell
# 1. Navigate to the folder where you saved the SSH keys
cd C:\Users\<YourUsername>\Downloads

# 2. Connect via SSH (replace key filename and public IP with yours)
ssh -i "your-ssh-key.key" ubuntu@<YOUR_SERVER_PUBLIC_IP>
```
*Type `yes` when prompted to verify host authenticity.*

---

## Step 5: Install and Configure coTURN on the VM
Once logged in, execute the following commands:

### 1. Install coTURN
```bash
sudo apt update && sudo apt install coturn -y && sudo systemctl stop coturn
```

### 2. Enable coTURN System Daemon
```bash
sudo sed -i 's/#TURNSERVER_ENABLED=1/TURNSERVER_ENABLED=1/' /etc/default/coturn
```

### 3. Backup Default Configuration
```bash
sudo mv /etc/turnserver.conf /etc/turnserver.conf.backup
```

### 4. Create and Edit coTURN Configuration File
```bash
sudo nano /etc/turnserver.conf
```
Paste the following configuration. 
> [!IMPORTANT]
> **NAT Mapping Correction**: Ensure you map your public IP directly to the private IP in `external-ip` using the slash (`/`) format so the TURN server knows it is running behind a NAT.
```conf
listening-port=3478
tls-listening-port=5349
listening-ip=<YOUR_SERVER_PRIVATE_IP>
external-ip=<YOUR_SERVER_PUBLIC_IP>/<YOUR_SERVER_PRIVATE_IP>
min-port=49152
max-port=65535
fingerprint
lt-cred-mech
user=<YOUR_TURN_USERNAME>:<YOUR_TURN_PASSWORD>
realm=<YOUR_REALM_NAME>
```
*Save and Exit: Press **Ctrl+O**, then **Enter**, then **Ctrl+X**.*

---

## Step 6: Configure OS-level Firewall (VPS)
```bash
# 1. Flush default OCI blocking rules
sudo iptables -F

# 2. Install persistent firewall utility (select "Yes" on the purple screen prompts)
sudo apt-get install iptables-persistent -y

# 3. Save the flushed firewall rules permanently
sudo netfilter-persistent save
```

---

## Step 7: Start and Monitor coTURN
```bash
# 1. Start the service
sudo systemctl start coturn

# 2. Verify status (should show green "active (running)")
sudo systemctl status coturn

# 3. Monitor live connection logs
sudo journalctl -u coturn -f
```
*Press **Ctrl+C** to stop watching live logs.*

---

## Step 8: WebRTC Client Configuration (Standard JS API)
To connect your WebRTC peer connection to the newly deployed coTURN server, initialize your `RTCPeerConnection` with the following standard ICE configuration parameters:

```javascript
const peerConnection = new RTCPeerConnection({
  iceServers: [
    {
      urls: [
        "stun:stun.l.google.com:19302",
        "stun:stun1.l.google.com:19302",
        "stun:<YOUR_SERVER_PUBLIC_IP>:3478"
      ]
    },
    {
      urls: [
        "turn:<YOUR_SERVER_PUBLIC_IP>:3478?transport=udp",
        "turn:<YOUR_SERVER_PUBLIC_IP>:3478?transport=tcp",
        "turn:<YOUR_SERVER_PUBLIC_IP>:5349?transport=udp",
        "turn:<YOUR_SERVER_PUBLIC_IP>:5349?transport=tcp"
      ],
      username: "<YOUR_TURN_USERNAME>",
      credential: "<YOUR_TURN_PASSWORD>"
    }
  ]
});
```
*Replace placeholders with your server's details. For Flutter/Dart, map these exact JSON key-value pairs into your `iceConfiguration` map.*
