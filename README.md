# AWS SSH Honeypot with Splunk SIEM Threat Detection Lab

## 🧠 Project Overview

This project simulates a real-world SOC environment using an AWS EC2 instance as a SSH honeypot. It captures unauthorized login attempts and forwards logs to Splunk Cloud for security monitoring and analysis.

The goal is to analyze attacker behavior such as brute-force attacks, invalid user attempts, and login patterns.

---

## 🏗️ Architecture

```text
Attacker Machine
      ↓
AWS EC2 (SSH Honeypot)
      ↓
/var/log/auth.log
      ↓
Splunk Universal Forwarder
      ↓
Splunk Cloud SIEM
      ↓
Security Analysis & Detection
