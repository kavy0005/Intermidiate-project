# Project 2 Report: Intermediate NIDS Operations

## 1. Objective
To deepen the capabilities of the NIDS by adding custom intruder detection rules and validating them against simulated attacks like Port Scanning and Brute Force.

## 2. Custom Rule Development
We moved beyond default rules to creating tailored signatures.
- **Rule Syntax**: Header (Action, Protocol, Source, Dest) + Options (Msg, Sid, Rev, Classtype).
- **Key Rules Created**:
  1.  `sid:1000002`: Detecting SSH Brute Force using `threshold` to track failed attempts.
  2.  `sid:1000003`: Detecting Port Scanning using `detection_filter`.

## 3. Attack Simulation
### Simulation 1: TCP Port Scan
- **Tool**: Nmap (`nmap -sS <target>`)
- **Observation**: Nmap sends rapid SYN packets to multiple ports.
- **Detection**: Snort triggered "Nmap TCP Scan Detected" alert.

### Simulation 2: SSH Brute Force
- **Tool**: Hydra (`hydra -l user -P passlist.txt ssh://<target>`)
- **Observation**: Rapid repeated connection attempts on port 22.
- **Detection**: Snort triggered "Potential SSH Brute Force Attack" after the 5th attempt.

## 4. Tuning & Optimization
Initial testing revealed some false positives with valid high-traffic administrators.
- **Solution**: Adjusted thresholds in `local.rules` to allow 5 attempts instead of 3 before alerting, reducing noise from accidental typos.

## 5. Summary
The system now proactively detects common reconnaissance and access attacks.
