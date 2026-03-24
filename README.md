# TRex-Inc---Issues-Tracking-Report

## Full Report
[Download Issues Tracking Report](https://github.com/Viney-Washington/TRex-Inc---Issues-Tracking-Report/blob/main/Viney%20Washington_%20%20Issues%20Tracking%20Report%20.pdf)

## Project Overview
Tracked and analyzed vulnerabilities identified in a Nessus scan using a structured issues tracking approach. The report documents vulnerabilities, risk scores, and remediation actions to support effective vulnerability management.

## Key Findings
- Identified multiple vulnerabilities across internal systems, including critical and medium severity issues  
- Evaluated vulnerabilities using CVSS scoring and DREAD risk analysis  
- Prioritized remediation based on exploitability, impact, and likelihood  

## Critical Vulnerabilities
- Apache Log4j Remote Code Execution (RCE) vulnerability allowing unauthenticated command execution  
- Apache Commons Text RCE vulnerability caused by unsafe input evaluation  
- Log4j End-of-Life exposure with no ongoing security support  

## Medium Risk Vulnerabilities
- SSL self-signed certificate enabling potential man-in-the-middle attacks  
- IP forwarding enabled, increasing risk of network traffic manipulation  
- Splunk version vulnerabilities requiring updates and configuration fixes  
- Remote Desktop Protocol (RDP) man-in-the-middle weakness  
- SSH Terrapin vulnerability impacting connection integrity  

## Remediation Actions
- Upgraded vulnerable software to secure versions  
- Implemented trusted SSL certificates  
- Disabled insecure configurations such as IP forwarding  
- Applied system hardening and secure configuration updates  
- Enforced patch management and continuous monitoring  

## Tools and Frameworks
- Nessus vulnerability scanner  
- Dradis reporting platform  
- CVSS v3 scoring methodology  
- DREAD risk model  

## Outcome
Improved visibility into system vulnerabilities, established a structured tracking process, and provided actionable remediation strategies to reduce risk and strengthen overall security posture.
