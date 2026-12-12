# Security Homelab

Hands-on cybersecurity threat hunting, SIEM investigations, threat intelligence analysis, and security lab projects built to develop practical skills for entry-level Security Operations Center (SOC), Cyber Threat Intelligence (CTI), and incident response roles.

## Lab Environment & Tooling
* **Host & Virtualization:** Windows 11 with WSL 2, Docker, and Portainer
* **SIEM & Telemetry:** Splunk Enterprise (`aws:cloudtrail`, `stream:smtp`, `osquery:results`)
* **Frameworks & Methods:** MITRE ATT&CK, log correlation, IOC/infrastructure pivoting, and structured incident reporting

## Completed Investigations

### Threat Hunts
* **[AWS Credential Compromise Threat Hunt (BOTS v3)](hunts/aws-cloudtrail-botsv3-credential-hunt/README.md)**
  * Investigated potential abuse of valid AWS cloud credentials (`T1078.004`) across 6,571 `aws:cloudtrail` events in Splunk.
  * Traced the leaked IAM key (`AKIAJOGCDXJ5NW5PXUPA`, `user/web_admin`) to a public GitHub file (`FrothlyBeers/BrewingIOT`, `MyDocuments/aws_credentials.bak`) and AWS Support Case `5244329601` via `stream:smtp`.
  * Isolated 646 failed API calls (including 576 `RunInstances` compute attempts), identified allowed session/identity calls (`GetCallerIdentity`, `GetSessionToken`, including temporary key `ASIAZB6TMXZ7LL6JBJQA`), and verified containment via `aws_ir` (`disableaccess_key`) on host `mars.i-08e52f8b5a034012d` using `osquery:results`.

## Upcoming Labs (Entry-Level SOC & CTI Focus)

* **SOC Triage & Alert Investigation:** Practice triaging authentication, endpoint, and web/network alerts in Splunk, separating false positives from true positives, and writing clear escalation notes.
* **CTI Indicator & Infrastructure Profiling:** Pivot on attacker infrastructure from investigations (source IPs, user agents, tooling signatures, and cloud API patterns) and map observed behaviors to MITRE ATT&CK and threat intelligence reports.
* **Phishing & Email Telemetry Analysis:** Inspect headers, sender/recipient metadata, and message bodies in email logs to spot spoofing, credential harvesting, and social engineering indicators.
* **Linux & Container Log Monitoring:** Track process execution, privilege changes, and container activity across Linux hosts and Docker/Portainer environments.
* **Detection Rule & Hunt Playbook Building:** Turn recurring investigation steps into repeatable Splunk searches, hunt hypotheses, and concise case summaries.
