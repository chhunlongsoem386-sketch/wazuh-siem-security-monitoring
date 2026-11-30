
# Wazuh SIEM Security Monitoring

### Blue Boy Shop | Cybersecurity Case Study

## Project Overview

This project documents my hands-on experience using Wazuh SIEM to monitor the Linux server hosting Blue Boy Shop (BBS), my university e-commerce thesis project.

The objective was to learn how security analysts collect logs, monitor endpoint activity, and investigate potential security events.

All monitoring was performed on an authorized system.

## Technologies Used

| Technology | Purpose |
|---|---|
| Wazuh SIEM | Centralized security monitoring |
| Wazuh Agent | Endpoint log collection |
| Ubuntu Linux | Monitored application server |
| Nginx | Web server and access logs |
| Cloudflare | Web traffic proxy and protection |
| DigitalOcean | Cloud hosting |
| Laravel and React | Monitored e-commerce application |

## Monitoring Architecture

Web Traffic → Cloudflare → Nginx Web Server → Wazuh Agent → Wazuh Manager → Security Dashboard

The Wazuh agent collects monitoring data from the Linux application server and sends it to the Wazuh manager for analysis.

## Practical Work

### 1. Wazuh Agent Verification

- Checked the Wazuh agent service.
- Verified that the production agent was active.
- Reviewed the connection between the monitored server and the Wazuh environment.

### 2. Web Server Log Monitoring

- Identified the Nginx access log.
- Configured web access log monitoring.
- Studied how HTTP requests appear in server logs.

Log source: `/var/log/nginx/access.log`

### 3. Security Monitoring

- Explored the Wazuh security dashboard.
- Studied centralized log collection.
- Practiced understanding normal web activity and potential security indicators.
- Documented the monitoring setup for cybersecurity coursework.

## Monitoring Use Cases

Examples of security events that can be investigated using web server logs include:

- Repeated failed login requests
- Unusual HTTP requests
- Unexpected access to sensitive paths
- Repeated requests from the same source
- Suspicious response patterns

These are monitoring use cases, not claims of confirmed attacks.

## Verification Status

| Activity | Status |
|---|---|
| Wazuh agent installation | Completed |
| Wazuh agent connectivity | Verified |
| Nginx log source identification | Completed |
| Security monitoring configuration | Completed |
| Controlled detection testing | Not documented as completed |

## Skills Demonstrated

- Linux server administration
- SIEM fundamentals
- Endpoint security monitoring
- Web server log analysis
- Security monitoring architecture
- Technical documentation

## Evidence

Sanitized monitoring screenshots and additional practical findings may be added to this repository.

Production credentials, private logs, customer information, and sensitive server configuration are not included.

## Author

**Soem Chhunlong**

Final-year Information Technology Student  
Build Bright University (BBU), Cambodia

Aspiring Cybersecurity Analyst
