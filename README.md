# Project 2: Advanced Rules & Attack Simulation (Month 2)

## Overview
This project builds upon the foundational NIDS setup by implementing custom detection rules and analyzing more sophisticated attack vectors. The focus is on rule syntax, writing custom signatures for specific threats (Port Scans, SSH Force), and tuning the system to reduce false positives.

## Deliverables
- **Custom Rule Set**: A `local.rules` file containing specific signatures.
- **Attack Simulations**: Documentation of Nmap TCP scans and SSH brute force attempts.
- **Alert Quality Analysis**: Review of false positives and rule tuning.

## Custom Rules Implemented
- **ICMP Flood**: Threshold-based detection.
- **SSH Brute Force**: Tracking failed login attempts from a single source.
- **TCP Scan**: Detecting rapid SYN packets.

## How to Use
1. Copy `local.rules` to `/etc/snort/rules/`.
2. Include the file in `snort.conf`: `include $RULE_PATH/local.rules`.
3. Restart Snort.
4. Simulate attacks using `nmap` or `hydra`.
