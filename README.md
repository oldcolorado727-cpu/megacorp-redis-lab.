# Lab Report: Megacorp Infrastructure Simulation
## Module 01: Host Discovery & Redis Database Exploitation

**Date:** June 25, 2026  
**Target Environment:** `megacorp-net` (Isolated Docker Bridge Network)  
**Assailant Cockpit:** Custom Kali Linux Container (`megacorp_console`)  
**Objective:** Programmatically build a tailored tactical console, map an isolated network segment, identify hidden services, and execute an unauthenticated database data-exfiltration and injection lifecycle.

---

## 🛠️ Phase 1: Infrastructure as Code (Lab Build)

### 1. The Tactical Blueprints (`Dockerfile`)
To bypass network bottlenecks and keep the lab lightweight, a custom surgical image was configured rather than spinning up a bloated, heavy OS.

```dockerfile
FROM kalilinux/kali-rolling

RUN apt-get update && apt-get install -y \
    nmap \
    redis-tools \
    iputils-ping \
    && apt-get clean
```

### 2. Compilation & Deployment
During implementation, default Docker bridge DNS resolution failed due to local Wi-Fi client isolation policies. The build was salvaged by forcing Docker to drop its virtual translation layer and hook directly into the host machine's internet pipeline (`--network=host`).

```bash
# Compile the custom tactical image using the host network stack
sudo DOCKER_BUILDKIT=0 docker build --network=host --no-cache -t megacorp-kali:custom .

# Purge any legacy unprivileged instances
sudo docker rm -f megacorp_console

# Launch the console with elevated raw-socket privileges required for deep packet manipulation
sudo docker run -d --name megacorp_console --network megacorp-net --privileged megacorp-kali:custom

# Establish an interactive TTY session inside the attack console
sudo docker exec -it megacorp_console bash
```

---

## 🔍 Phase 2: Active Reconnaissance & Network Mapping

### 1. Local Network Footprinting
Once inside the console, checking local interfaces revealed the internal subnet boundary.

```bash
hostname -I
```

### 2. Ping Sweep (`Host Discovery`)
A half-open ping sweep was initiated across the full `/24` CIDR block to map live assets on the virtual switch.

```bash
nmap -sn 172.18.0.0/24
```

> [!info] **Initial Mapping State:**
> Discovering only **2 hosts up**: The virtual gateway (`.1`) and the attack console itself. The network landscape was initially clear of target elements.

### 3. Target Materialization
Simulating a live corporate target, a high-value database was spun up on the network via an external administrative pipeline:
```bash
sudo docker run -d --name megacorp_vault --network megacorp-net redis:alpine
```

Re-running the ping sweep confirmed **3 hosts up**, identifying the live footprint of the target vault.

---

## 🚷 Phase 3: Vulnerability Enumeration & Weaponization

### 1. Evading Blind Port Identification
A baseline port scan of the target IP checked the default top 1,000 corporate ports. Nmap reported **1,000 closed ports**. 

> [!warning] **The Custom Port Trap**
> The database was running Redis on its native **Port 6379**, which sits outside Nmap’s standard automated lookup list. Security through obscurity was broken by targeting the port directly:

```bash
nmap -p 6379 <target_ip>
```

**Results:**
* **Port:** 6379/tcp
* **State:** `open`
* **Service:** `redis`

### 2. Direct Database Interrogation
Leveraging pre-baked `redis-tools`, a remote TCP connection query was established across the network directly into the target's socket.

```bash
redis-cli -h <target_ip>
```
The prompt successfully shifted to the interactive database stream: `172.18.0.x:6379>`.

---

## 💥 Phase 4: Exploitation & Post-Exploitation (Planting the Flag)

### 1. Authentication Bypass Verification
Testing for missing security controls, a global memory query was executed:
```text
KEYS *
```
**Response:** `(empty array)`

> [!success] **Exploit Confirmed**
> Because the server did not return an `(error) NOAUTH` rejection, the database was confirmed to have completely unauthenticated administrative remote access open to the network.

### 2. Data Injection & Payload Placement
To simulate a permanent post-exploitation vector and leave forensic evidence of full compromise, a high-value operational payload was written directly to the database's volatile memory cache:

```text
SET secret_project "Project Megacorp-Quantum-Drive"
# Response: OK
```

### 3. Exfiltration Proof
```text
GET secret_project
# Response: "Project Megacorp-Quantum-Drive"
```

---

## 🛡️ Remediation Blueprint (How to Fix It)
To secure the Megacorp target asset against this exact exploit vector, the following defensive configurations must be enforced in the `redis.conf` file:
1. **Enable Authentication:** Require a strong password using the `requirepass` or ACL configuration directives.
2. **Network Binding:** Alter the network bind array (`bind 127.0.0.1`) to ensure the service only listens on local loopback, preventing exposure to external network interfaces.

---
*Documentation curated for Obsidian PKM Vault. Prepared by Jonathan Johnson.*
