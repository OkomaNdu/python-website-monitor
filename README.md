# Python Website Monitor

> Automated health monitoring and self-healing for an Nginx website running in Docker on a Linode cloud server.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Infrastructure Setup](#infrastructure-setup)
  - [Provision a Linode Instance](#1-provision-a-linode-instance)
  - [Install Docker](#2-install-docker-on-the-server)
  - [Deploy Nginx](#3-deploy-the-nginx-container)
  - [Verify Deployment](#4-verify-the-deployment)
- [SSH Key Configuration](#ssh-key-configuration)
- [Local Environment Setup](#local-environment-setup)
  - [Create a Virtual Environment](#1-create-a-virtual-environment)
  - [Install Dependencies](#2-install-dependencies)
  - [Set Environment Variables](#3-set-environment-variables)
- [Script Configuration](#script-configuration)
- [Usage](#usage)
- [Code Walkthrough](#code-walkthrough)
- [Recovery Flow](#recovery-flow)
- [Technologies Used](#technologies-used)
- [Troubleshooting](#troubleshooting)

---

## Overview

This project implements a Python-based website monitoring solution that continuously checks the availability of an Nginx web server deployed via Docker on a Linode cloud instance. When downtime is detected, the system automatically:

- Sends email alerts via Gmail SMTP
- Restarts the Docker container via SSH
- Reboots the entire Linode server via the Linode API (if the server is unreachable)

---

## Architecture

```mermaid
graph LR
    subgraph Local Machine
        A[monitor-website.py]
    end

    subgraph Linode Cloud
        B[Linode API]
        subgraph Linode Server - Debian
            C[Docker Engine]
            D[nginx-app\nPort 8080 → 80]
        end
    end

    E[Gmail SMTP Server]

    A -- "HTTP GET :8080\n(health check)" --> D
    A -- "SSH\n(docker start nginx-app)" --> C
    A -- "API call\n(reboot server)" --> B
    A -- "SMTP\n(email alert)" --> E
    B -. "manages" .-> C
```

---

## How It Works

The script runs a scheduled health check every **5 seconds**:

| Scenario | Action Taken |
|---|---|
| HTTP 200 (site healthy) | Log success, no action |
| HTTP non-200 (site error) | Send email alert, restart Docker container via SSH |
| Connection error (server unreachable) | Send email alert, reboot Linode server via API, wait for recovery, restart Docker container via SSH |

---

## Prerequisites

| Requirement | Details |
|---|---|
| Python | 3.12 or higher |
| Linode Account | Active server instance (Nanode or higher) |
| Docker | Installed on the Linode server |
| SSH Key Pair | Configured between local machine and remote server |
| Gmail Account | With an [App Password](https://support.google.com/accounts/answer/185833) enabled |

---

## Infrastructure Setup

### 1. Provision a Linode Instance

Create a Linode instance (e.g., Nanode) through the [Linode Cloud Manager](https://cloud.linode.com). Note the server's public IP address.

### 2. Install Docker on the Server

SSH into the server and install Docker:

```bash
ssh root@<LINODE_IP>

# Update packages and install prerequisites
apt update
apt install ca-certificates curl

# Add Docker's official GPG key and repository
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# Install Docker Engine
apt update
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 3. Deploy the Nginx Container

```bash
docker run -d --name nginx-app -p 8080:80 nginx
```

> **Note:** The `--name nginx-app` flag assigns a stable container name. The monitoring script references this name to restart the container, avoiding dependency on ephemeral container IDs.

### 4. Verify the Deployment

```bash
curl http://<LINODE_IP>:8080
```

You should see the default Nginx welcome page confirming the server is operational.

---

## SSH Key Configuration

The monitoring script uses SSH key-based authentication to execute remote Docker commands. Copy your public key to the server:

```bash
ssh-copy-id -i ~/.ssh/id_rsa root@<LINODE_IP>
```

Verify passwordless login:

```bash
ssh root@<LINODE_IP>
```

The public key can also be added through the Linode Cloud Manager under **Profile > SSH Keys**.

---

## Local Environment Setup

### 1. Create a Virtual Environment

```bash
cd automation-project
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install Dependencies

```bash
pip install requests paramiko linode_api4 schedule
```

| Package | Purpose |
|---|---|
| `requests` | HTTP requests to check website health |
| `paramiko` | SSH client for remote Docker container management |
| `linode_api4` | Linode API client for server lifecycle management |
| `schedule` | Job scheduling for periodic monitoring |

The following standard library modules are also used (no installation needed): `smtplib`, `os`, `time`.

### 3. Set Environment Variables

The script reads credentials from environment variables to keep sensitive data out of source code.

**Option A: Terminal**

```bash
export EMAIL_ADDRESS="your-email@gmail.com"
export EMAIL_PASSWORD="your-gmail-app-password"
export LINODE_TOKEN="your-linode-api-token"
```

**Option B: PyCharm Run Configuration**

1. Go to **Run > Edit Configurations**
2. Select the `monitor-website` configuration
3. Click **Environment variables** and add:

| Variable | Value |
|---|---|
| `EMAIL_ADDRESS` | Your Gmail address |
| `EMAIL_PASSWORD` | Your Gmail App Password |
| `LINODE_TOKEN` | Your Linode API token |
| `PYTHONUNBUFFERED` | `1` (ensures real-time console output) |

**Variable details:**

| Variable | Description |
|---|---|
| `EMAIL_ADDRESS` | Gmail address used to send and receive alerts |
| `EMAIL_PASSWORD` | Gmail [App Password](https://support.google.com/accounts/answer/185833) (not your regular password) |
| `LINODE_TOKEN` | API token from Linode Cloud Manager (**Profile > API Tokens**) with Read/Write Linode permissions |

---

## Script Configuration

Update these values in `monitor-website.py` to match your environment:

| Parameter | Location in Code | Description |
|---|---|---|
| Linode Instance ID | `client.load(linode_api4.Instance, <ID>)` | Your Linode's numeric instance ID |
| Server IP | `ssh.connect(hostname='...')` | Your Linode server's public IP address |
| Site URL | `requests.get('http://...')` | The public URL of your Nginx site |
| SSH Key Path | `key_filename='...'` | Absolute path to your private SSH key |

---

## Usage

**From the terminal:**

```bash
source .venv/bin/activate
python monitor-website.py
```

**From PyCharm:**

Run the `monitor-website` configuration directly (environment variables are pre-configured in the run configuration).

**Expected output:**

```
Application is running successfully!
Application is running successfully!
Connection error happened: ...
Sending an email...
Rebooting the server...
Restarting the application...
Application is running successfully!
```

---

## Code Walkthrough

### Imports and Configuration (Lines 1-11)

```python
import requests          # HTTP requests to check website status
import smtplib           # Built-in SMTP client for sending email alerts
import os                # Read environment variables
import paramiko          # SSH client to run commands on the remote server
import linode_api4       # Linode API SDK to manage server lifecycle
import time              # sleep() for delays between checks
import schedule          # Runs the monitor function on a repeating interval
```

Credentials are loaded from environment variables via `os.environ.get()` so they are never hardcoded in the script.

### `restart_server_and_container()` (Lines 14-28)

Called when the server is completely unreachable. This is the most severe recovery path:

1. Authenticates with the Linode API using `LINODE_TOKEN`
2. Loads the specific Linode instance by its numeric ID
3. Issues a reboot command via `nginx_server.reboot()`
4. Enters a polling loop, checking the server status every 5 seconds via the Linode API
5. Once the status becomes `'running'`, waits an additional 5 seconds for services to initialize, then calls `restart_container()`

### `send_notification()` (Lines 30-37)

Sends an email alert when the site goes down:

1. Opens an SMTP connection to Gmail on port 587
2. Upgrades to TLS encryption with `starttls()`
3. Identifies the client with `ehlo()`
4. Logs in using the Gmail App Password
5. Sends an email with subject "SITE DOWN" containing the error details

### `restart_container()` (Lines 39-46)

SSHs into the Linode server to restart the Docker container:

1. Creates a Paramiko SSH client and auto-accepts unknown host keys
2. Connects using the private SSH key (`id_rsa`) for authentication
3. Executes `docker start nginx-app` remotely
4. Prints the command output and closes the SSH connection

### `monitor_application()` (Lines 48-62)

The core monitoring function with two recovery paths:

- **`try` block** -- Sends an HTTP GET request to the Nginx site
  - **Status 200**: Logs success, no action needed
  - **Non-200 status**: Container is returning errors. Sends an email alert and restarts just the Docker container via SSH
- **`except` block** -- Catches connection errors (server unreachable). Sends an email alert, then triggers a full server reboot followed by a container restart

### Scheduler Loop (Lines 65-69)

```python
schedule.every(5).seconds.do(monitor_application)

while True:
    schedule.run_pending()
    time.sleep(1)
```

- Registers `monitor_application` to execute every 5 seconds
- The infinite loop checks for pending scheduled jobs every 1 second, keeping CPU usage low

---

## Recovery Flow

```mermaid
flowchart TD
    A([Every 5 seconds]) --> B[monitor_application]
    B --> C{HTTP GET\nsite health check}

    C -- "Status 200" --> D[Log: Application\nis running successfully]
    D --> A

    C -- "Non-200 Status" --> E[send_notification\nemail alert]
    E --> F[restart_container\nSSH → docker start nginx-app]
    F --> A

    C -- "Connection Error\nserver unreachable" --> G[send_notification\nemail alert]
    G --> H[restart_server_and_container]
    H --> I[Reboot server\nvia Linode API]
    I --> J{Poll server status\nevery 5 seconds}
    J -- "Not running" --> J
    J -- "Status: running" --> K[Wait 5s for\nservices to initialize]
    K --> L[restart_container\nSSH → docker start nginx-app]
    L --> A

    style D fill:#2d6a4f,color:#fff
    style E fill:#d62828,color:#fff
    style G fill:#d62828,color:#fff
    style F fill:#e76f51,color:#fff
    style L fill:#e76f51,color:#fff
    style I fill:#f4a261,color:#000
```

---

## Technologies Used

| Technology | Role |
|---|---|
| **Python 3.12** | Core scripting language |
| **Linode** | Cloud infrastructure provider |
| **Docker** | Container runtime for Nginx |
| **Nginx** | Web server running inside Docker |
| **Paramiko** | SSH automation for remote commands |
| **Linode API v4** | Server lifecycle management (reboot) |
| **Gmail SMTP** | Email alert delivery |
| **Schedule** | Periodic task execution |

---

## Troubleshooting

| Issue | Solution |
|---|---|
| SSH authentication failed | Ensure your public key is on the server (`ssh-copy-id`) and the `key_filename` path in the script is correct |
| Connection refused on port 8080 | Verify the Docker container is running (`docker ps`) and named `nginx-app` |
| Email not sending | Ensure you're using a Gmail [App Password](https://support.google.com/accounts/answer/185833), not your regular password |
| Linode API errors | Verify `LINODE_TOKEN` has Read/Write permissions for Linodes and the instance ID is correct |
| `PYTHONUNBUFFERED` not set | Add `PYTHONUNBUFFERED=1` to environment variables for real-time console output in PyCharm |
