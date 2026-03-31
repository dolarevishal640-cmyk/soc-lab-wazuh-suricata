# ðŸ” SOC Analyst Home Lab: Wazuh + Suricata + DVWA

## ðŸ“Œ Project Overview
This project demonstrates a complete SOC (Security Operations Center) home lab where I simulated real-world cyber attacks and detected them using SIEM and IDS tools.

## ðŸ› ï¸ Tools & Technologies
- Wazuh (SIEM)
- Suricata (IDS)
- DVWA (Damn Vulnerable Web Application)
- Kali Linux (Attacker Machine)
- Ubuntu (Agent Machine)

## ðŸ—ï¸ Architecture
Attacker (Kali Linux)
        â†“
Target (DVWA on Ubuntu Agent)
        â†“
Suricata (Network IDS)
        â†“
Wazuh Agent â†’ Wazuh Manager â†’ Dashboard

## âš™ï¸ Setup Steps

### 1. Wazuh Setup
- Installed Wazuh Manager on Ubuntu
- Connected agent machine
- Verified logs collection

### 2. Suricata Setup
- Installed Suricata IDS
- Configured correct network interface
- Enabled rules using `suricata-update`

### 3. DVWA Setup
- Installed DVWA on Apache server
- Configured database
- Set security level to low for testing

## ðŸš¨ Attacks Simulated

### ðŸ”¹ 1. SSH Brute Force
- Multiple failed login attempts
- Detected in `/var/log/auth.log`
- Wazuh alert generated

### ðŸ”¹ 2. FTP Login Failure
- Anonymous login attempts
- Detected via PAM logs
- Wazuh rule triggered

### ðŸ”¹ 3. SQL Injection
- Payload: `' OR 1=1 --`
- Detected by Suricata rules
- Alert forwarded to Wazuh dashboard

### ðŸ”¹ 4. Telnet Login Attempt
- Simulated insecure login
- Logged and detected as authentication failure

## ðŸ“Š Logs & Monitoring

- Auth Logs: `/var/log/auth.log`
- Suricata Logs: `/var/log/suricata/fast.log`
- Wazuh Alerts: Dashboard & JSON logs

## ðŸ§  Key Learnings

- Difference between host-based and network-based detection
- Importance of network traffic visibility (localhost vs real IP)
- Troubleshooting IDS issues (interface, rules, traffic flow)
- Real-world SOC alert analysis

## ðŸ“¸ Screenshots
(Add screenshots here)
- Wazuh Dashboard
- Suricata Alerts
- Attack Logs

## ðŸš€ Outcome

- Successfully detected multiple attack types
- Built a working SOC monitoring lab
- Gained hands-on experience in SIEM & IDS tools

## ðŸ”— Author
Vishal Dolare  
Cybersecurity Enthusiast | SOC Analyst Aspirant