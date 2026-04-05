
# 🧠 Mini SRE Lab – AWS Monitoring & Reliability Project

This project is a simple **Site Reliability Engineering (SRE) style lab** built on AWS.

The goal was to go beyond just deploying a service, and instead focus on:
- monitoring
- reliability
- failure detection
- service recovery

---

# 🚀 Project Overview

I deployed a basic web application on an AWS EC2 instance and monitored it using:

- **Prometheus** (metrics collection)
- **Blackbox Exporter** (uptime checks)
- **Grafana** (visual dashboards)

I then simulated a failure to observe how the system behaved and how quickly the issue could be detected and resolved.

---

# 🏗️ Architecture

```text
User → EC2 (NGINX Web App)
           ↓
   Blackbox Exporter (HTTP checks)
           ↓
      Prometheus (metrics)
           ↓
       Grafana (dashboard)

# mini-sre-lab
A mini SRE-style AWS project using Prometheus, Grafana, and Blackbox Exporter to monitor website availability and latency.

