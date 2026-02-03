# Apache Guacamole Configuration on Ubuntu 24.04

**Document Version:** 1.0
**Last Updated:** February 2026
**Document Type:** Internal / Corporate Technical Documentation

---

## Overview

This document provides a precise, step-by-step procedure to configure **Apache Guacamole** on **Ubuntu 24.04 LTS** using **Docker** and **Docker Compose**.
The setup uses a prebuilt Docker Compose repository to deploy Guacamole in a containerized environment.

This documentation is written for system administrators and DevOps engineers.

---

## Prerequisites

* Ubuntu 24.04 LTS (fresh or existing installation)
* Root or sudo privileges
* Stable internet connectivity

---

## Part 1: Installation of Docker and Docker Compose

### Step 1: Update the System

```bash
sudo apt update && sudo apt upgrade -y
```

---

### Step 2: Install Required Packages

```bash
sudo apt install -y ca-certificates curl gnupg lsb-release
```

---

### Step 3: Add Docker’s Official GPG Key

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

---

### Step 4: Add Docker Repository

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

---

### Step 5: Install Docker Engine and Docker Compose Plugin

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

### Step 6: Verify Docker Installation

```bash
docker --version
```

---

### Step 7: Enable and Start Docker Service

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

---

## Part 2: Installation of Apache Guacamole

### Step 1: Clone the Guacamole Docker Compose Repository

```bash
git clone https://github.com/boschkundendienst/guacamole-docker-compose.git
```

---

### Step 2: Create and Navigate to Working Directory

> **Note:** Perform the following steps as the root user or using sudo.

```bash
mkdir guacamole-docker-compose
cd guacamole-docker-compose
```

---

### Step 3: Update Docker Compose Configuration

Edit the Docker Compose configuration file using `nano`:

```bash
nano docker-compose.yml
```

Apply the following changes:

* Remove or disable **NGINX** service (if present)
* Expose Guacamole on a custom port:

```yaml
ports:
  - "8081:8080"
```

Save and exit the file.

---

### Step 4: Prepare and Launch Guacamole Containers

Run the preparation script:

```bash
./prepare.sh
```

Start the containers in detached mode:

```bash
docker compose up -d
```

---

## Accessing Apache Guacamole

Once the containers are running, access Guacamole using the following URL:

```
http://<SERVER_IP>:8081
```

### Default Credentials

* **Username:** guacadmin
* **Password:** guacadmin

> **Security Notice:** It is strongly recommended to change the default credentials immediately after first login.

---

## Verification

To verify running containers:

```bash
docker ps
```

Ensure all Guacamole-related containers are in the **Up** state.

---

## Notes and Recommendations

* This setup is suitable for development, testing, and internal lab environments.
* For production deployments, consider:

  * External database configuration
  * TLS/HTTPS termination
  * Secure credential management
  * Backup and monitoring

---

**End of Document**
