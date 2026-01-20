# My Personal HomeLab: Secure, Scalable, and $0 Hosting



This repository documents the methodology and architecture I used to transform an aging laptop into a high-performance HomeLab. By leveraging Linux, Docker, and Cloudflare Zero Trust, I created a secure environment to host applications to the open internet without exposing my home IP or opening router ports.

![Port mapping](image/Screenshot 2026-01-20 100126.png)

## The Tech Stack
### Hardware

You don't need enterprise-grade rack servers to start. I repurposed an old Windows laptop to take advantage of its built-in UPS (the battery) and low power consumption.

* **CPU**: [Insert Model, e.g., Intel i5-8250U]

* **RAM**: [Insert Amount, e.g., 16GB DDR4]

* **GPU**: [Insert Model or "Integrated Graphics"]

### Software & Services

* **OS**: Linux (Ubuntu/Debian recommended). Linux offers superior resource management and native Docker performance, avoiding the virtualization overhead found in Windows (WSL2) or macOS.

* **Networking**: Cloudflare Zero Trust. Instead of traditional (and risky) port forwarding, I use Cloudflare Tunnels to create a secure, outbound-only connection to the global network.

* **Orchestration**: Docker & Docker Compose. All services are containerized for portability and environment isolation.

## Step 1: Base System Configuration

**1. Linux Installation**

If it's an old hardware, I can't emphasize enough how efficient Linux distros are, 90% of your system resources go to your apps. It also provides native docker performance as on windows/mac, containers actually run inside a hidden linux virtual machine (like WSL or VMware). Also about 90%+ web servers in the world run on Linux.

Honestly there are millions of tutorials out there, most possibly better than what I can do here, so ill keep it short:
* Choose a lightweight distro (like Ubuntu Server or Debian). 
* Create a bootable USB drive using tools like Rufus or Etcher.
* Boot into the BIOS and disable Secure Boot if necessary to allow the Linux installation.


**2. Docker Engine & Docker Desktop**

While the CLI is powerful, I use Docker Desktop for Linux to leverage Docker Hub integration and a visual overview of container health.Install the Docker Engine via the terminal.

Also Install Docker Desktop as its feature, **docker hub** allows you to just type in the mainstream service/application you want to run and it will provide you with a pre-packaged docker image and its compose.yml configurations, will make your life a thousand times easier!
Below are some resources to do that.


## Step 2: Cloudflare Zero Trust Integration

Cloudflare acts as the secure gateway between your HomeLab and the world.

**The Connector:** A lightweight daemon (run as a Docker container) that sits inside your lab and "calls out" to Cloudflare.

**The Tunnel:** A secure pipe that directs traffic from your custom domain (e.g., app.yourdomain.com) through the connector and into your specific Docker container.
Deployment Steps:

**Create a Tunnel:** Navigate to the Cloudflare Zero Trust Dashboard > Networks > Tunnels.
Configure the Connector: Choose Docker as your environment. Cloudflare will provide a docker run command.

**Optimization:** I recommend adding this connector configuration into your main docker-compose.yml file to ensure the tunnel starts automatically along with all your application, with your lab.


## Step 3: Deployment Workflow (The $0 Hosting Guide)
To publish a new application to the web, follow this repeatable 4-step workflow:

**1. Containerize the App**

Define your service in your docker-compose.yml. Crucial: You must assign a container_name.
YAML

    services:
        my-web-app:
        image: nginx:latest
        container_name: lab_web_server
        restart: always
        # No need to map ports to the host! Cloudflare talks to the container directly.

**2. Define the Routing**

In the Cloudflare Dashboard, navigate to Access > Tunnels > [Your Tunnel] > Public Hostname.

**3. Configure the Public Route**

    Public Hostname: myapp.yourdomain.com
    Service Type: HTTP
    URL: container_name:port (e.g., lab_web_server:80)

**4. Verification**

Because Cloudflare manages the SSL certificates and DNS, your app will be live at a secure https URL within seconds—all without touching your router settings.

## Key Benefits of this Setup
**Zero Cost:** Leveraging old hardware and Cloudflare's free tier.

**Enhanced Security:** No open ports on your home router; protected by Cloudflare's WAF and DDoS protection.

**Portability:** To move the lab to a new machine, simply move the compose.yml file and the Docker volumes.
