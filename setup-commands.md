# DVWA Lab — Environment Setup Guide

<div align="center">

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![DVWA](https://img.shields.io/badge/Target-DVWA-critical?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab_Status-Operational-brightgreen?style=for-the-badge)

_Step-by-step guide to deploying a fully isolated, Docker-based DVWA penetration testing lab on Kali Linux._

</div>

---

## About This Guide

This document walks through the complete setup of the **Damn Vulnerable Web Application (DVWA)** lab environment used for hands-on web application penetration testing. The entire lab runs inside **Docker** on a **Kali Linux Virtual Machine**, which means the target application is fully isolated from your host system — making it safe to exploit, reset, and restart at any time without affecting anything outside the VM.

Understanding _why_ Docker is used here is important: rather than installing DVWA directly onto Kali Linux, containerization gives us a clean, reproducible environment that can be torn down and rebuilt in seconds. This mirrors how real-world security teams manage isolated testing environments.

---

## Lab Architecture

```
┌─────────────────────────────────────────────┐
│           Host Machine (Windows/Mac)        │
│                                             │
│  ┌──────────────────────────────────────┐   │
│  │     Kali Linux VM (VirtualBox)       │   │
│  │                                      │   │
│  │  ┌────────────────────────────────┐  │   │
│  │  │     Docker Container           │  │   │
│  │  │   DVWA  →  Port 8080:80        │  │   │
│  │  └────────────────────────────────┘  │   │
│  │                                      │   │
│  │   Burp Suite  |  OWASP ZAP  |  Hydra │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

---

## Part 1 — Initial Setup (First Time Only)

This section covers everything you need to do once to get the lab running for the first time.

---

### Step 1 — Update the System

Before installing anything, always update your Kali Linux package list to ensure you're pulling the latest, most stable versions of all packages.

```bash
sudo apt update
```

> **Why this matters:** Skipping this step can cause package conflicts or install outdated versions of Docker, which may behave unexpectedly.

---

### Step 2 — Install Docker

Install the Docker engine using Kali's package manager. The `-y` flag automatically confirms all prompts so the installation runs without interruption.

```bash
sudo apt install docker.io -y
```

---

### Step 3 — Start & Enable the Docker Service

Starting the Docker service makes it active right now. Enabling it ensures Docker automatically starts every time the VM boots, so you never have to manually start it again.

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

---

### Step 4 — Verify Docker is Working

Confirm the installation was successful by checking the Docker version. If a version number is returned, Docker is correctly installed and running.

```bash
docker --version
```

**Expected output:**

```
Docker version 24.x.x, build xxxxxxx
```

---

### Step 5 — Deploy the DVWA Container

This single command pulls the DVWA Docker image from the registry and launches it as a running container. Here's what each flag means:

```bash
sudo docker run -d -p 8080:80 vulnerables/web-dvwa
```

| Flag                   | Meaning                                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| `-d`                   | Runs the container in the **background** (detached mode) so your terminal stays free                     |
| `-p 8080:80`           | Maps **port 8080** on your Kali VM to **port 80** inside the container (where DVWA's web server listens) |
| `vulnerables/web-dvwa` | The official DVWA Docker image pulled from Docker Hub                                                    |

---

### Step 6 — Confirm the Container is Running

Verify the container started successfully. You should see the DVWA container listed with a status of `Up`.

```bash
sudo docker ps
```

**Expected output:**

```
CONTAINER ID   IMAGE                  STATUS         PORTS
a1b2c3d4e5f6   vulnerables/web-dvwa   Up 2 minutes   0.0.0.0:8080->80/tcp
```

> **Take note of your `CONTAINER ID`** — you'll need it if you ever want to stop, restart, or remove the container.

---

### Step 7 — Access DVWA in the Browser

Open **Mozilla Firefox** inside Kali Linux and navigate to:

```
http://localhost:8080
```

On the DVWA setup page, click the **"Create / Reset Database"** button. This initializes the database DVWA needs to function. Once done, you'll be redirected to the login page.

**Default Login Credentials:**

```
Username: admin
Password: password
```

> These are intentionally weak credentials — demonstrating exactly the kind of authentication vulnerability this lab is designed to teach you to exploit.

---

## Part 2 — Restarting the Lab After a VM Reboot

Every time you shut down and restart your Kali Linux VM, Docker itself will restart automatically (because we enabled it in Step 3), but the DVWA container may not. Here's how to get back up and running quickly.

---

### Step 1 — Start the Docker Service (if not already running)

```bash
sudo systemctl start docker
```

---

### Step 2 — Check If the Container Is Still Running

```bash
sudo docker ps
```

If your DVWA container appears in the list with a status of `Up`, you're done — just open the browser and continue. If the container is **not** listed, proceed to the next step.

---

### Step 3 — Find and Restart the Stopped Container

If the container stopped, it still exists on your system — it just needs to be started again. List **all** containers (including stopped ones) to find it:

```bash
sudo docker ps -a
```

Once you have the `CONTAINER_ID`, restart it with:

```bash
sudo docker start CONTAINER_ID
```

Then open your browser and go to `http://localhost:8080` — the lab is ready.

---

### Step 4 — If the Container Is Completely Missing (Full Redeploy)

In rare cases (such as if the container was deleted), you'll need to redeploy DVWA from scratch. Simply re-run the original launch command:

```bash
sudo docker run -d -p 8080:80 vulnerables/web-dvwa
```

This re-pulls the image and creates a fresh container. Repeat Step 7 from Part 1 to reinitialize the database.

---

## Optional — Container Management Commands

These commands are useful for cleanly managing the lifecycle of your DVWA container when you're done with a testing session.

```bash
# Stop a running container (graceful shutdown)
sudo docker stop CONTAINER_ID

# Remove a stopped container entirely
sudo docker rm CONTAINER_ID

# Stop AND remove in one command
sudo docker rm -f CONTAINER_ID

# View all containers (running and stopped)
sudo docker ps -a

# View downloaded Docker images on your system
sudo docker images
```

---

## Security Level Configuration

Once logged into DVWA, it's important to configure the **Security Level** before testing. This controls how vulnerable each module is. For initial testing, start at **Low** and progressively increase to simulate more realistic hardening.

Navigate to: **DVWA Security** tab in the left sidebar.

| Security Level | Description                                                                 |
| -------------- | --------------------------------------------------------------------------- |
| **Low**        | No protections — ideal for first-time exploitation and learning payloads    |
| **Medium**     | Basic filtering applied — requires slightly more advanced bypass techniques |
| **High**       | Strong protections — tests advanced exploitation skills                     |
| **Impossible** | Represents securely coded best practices — used for comparison              |

> **Pro Tip:** Start every vulnerability module at **Low**, successfully exploit it, then gradually raise the security level. This approach builds a clear understanding of how defenses work and how they can be bypassed.

---

## Setup Checklist

Use this as a quick reference before every testing session:

```
[ ] Kali Linux VM is running
[ ] Docker service is active       →  sudo systemctl start docker
[ ] DVWA container is running      →  sudo docker ps
[ ] DVWA accessible in browser     →  http://localhost:8080
[ ] Database initialized           →  Click "Create / Reset Database"
[ ] Security level set             →  DVWA Security tab → Low (to start)
[ ] Burp Suite proxy configured    →  Firefox → Proxy → 127.0.0.1:8080
```

---

## Related Files

| File                             | Description                                                            |
| -------------------------------- | ---------------------------------------------------------------------- |
| [`README.md`](./README.md)       | Full project overview, vulnerabilities, and exploitation documentation |
| [`payloads.txt`](./payloads.txt) | All payloads used during testing, organized by vulnerability type      |
| [`screenshots/`](./screenshots/) | Proof-of-exploitation screenshots for each vulnerability               |

---

<div align="center">

**Part of the DVWA Penetration Testing Lab Project**

_By Hariom Bhatt — B.Tech CSE | Cybersecurity Enthusiast_

</div>
