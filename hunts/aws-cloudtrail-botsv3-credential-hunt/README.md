# AWS Credential Compromise Threat Hunt (BOTS v3)

## Overview
Investigated potential abuse of valid AWS cloud credentials (`MITRE ATT&CK T1078.004`) across 6,571 `aws:cloudtrail` events in the Splunk BOTS v3 dataset (`index=botsv3`), running Splunk in Docker on WSL 2.

## Key Findings
* **Compromised Identity:** `arn:aws:iam::622676721278:user/web_admin` (long-term access key `AKIAJOGCDXJ5NW5PXUPA`, plus temporary STS key `ASIAZB6TMXZ7LL6JBJQA`).
* **Root Cause:** Access key `AKIAJOGCDXJ5NW5PXUPA` and its secret key were exposed in a public GitHub file (`FrothlyBeers/BrewingIOT`, `MyDocuments/aws_credentials.bak`), triggering AWS Support Case `5244329601` (`stream:smtp`).
* **Attacker Activity:** 646 failed API calls across four external IPs (`139.198.18.205`, `35.153.154.221`, `209.107.196.112`, `82.102.18.111`) using Boto3 scripts and ElasticWolf, including 576 failed `RunInstances` calls, cloud enumeration, and IAM user/key creation attempts. Allowed calls were limited to `GetCallerIdentity` (16) and `GetSessionToken` (1).
* **Containment:** Confirmed via `osquery:results` on host `mars.i-08e52f8b5a034012d` running `/usr/local/bin/aws_ir key-compromise --access-key-id AKIAJOGCDXJ5NW5PXUPA --plugins disableaccess_key`.

## MITRE ATT&CK Mapping
* **T1552.001** — Unsecured Credentials: Credentials In Files
* **T1078.004** — Valid Accounts: Cloud Accounts
* **T1087.004** — Account Discovery: Cloud Account
* **T1580** — Cloud Infrastructure Discovery
* **T1098.001** — Account Manipulation: Additional Cloud Credentials
* **T1136.003** — Create Account: Cloud Account
* **T1496** — Resource Hijacking

## Files in This Folder
* [Threat Hunt Report](report/AWS_CloudTrail_Threat_Hunt_Report-v2.docx)
* [Splunk Hunt Queries](queries/splunk_hunt_queries.spl)
