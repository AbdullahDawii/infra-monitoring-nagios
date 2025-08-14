# Infra Monitoring with Nagios and NRPE

## 📌 Project Description
This project sets up an **infrastructure monitoring solution** using **Nagios Core** as the monitoring master and **NRPE (Nagios Remote Plugin Executor)** as the agent installed on client machines.  
It allows system administrators to monitor resources such as CPU load, memory usage, disk utilization, and running services across multiple servers in real-time.

## 🏗️ Architecture
- **Nagios Master Server**: Centralized monitoring server responsible for collecting and visualizing data.
- **NRPE Agents**: Installed on remote Linux hosts to execute local checks and send results back to Nagios.
- **Nagios Plugins**: Provide pre-built scripts to monitor various services and system resources.

## ⚙️ Features
- Monitor CPU, Memory, Disk, and Network usage.
- Service monitoring (HTTP, SSH, MySQL, etc.).
- Alerts and notifications when thresholds are exceeded.
- Custom plugins support.



<img width="1910" height="1029" alt="nagios" src="https://github.com/user-attachments/assets/9dcea924-efb6-4fe7-b533-52e8efc75a73" />
