# VIGILITH
### The Watchful Stone

**Security Monitoring | Detection Engineering | Threat Intelligence | Incident Response | Cloud Security**

Vigilith is an integrated security monitoring, threat detection and incident response platform designed to provide visibility across endpoint, network and cloud environments. It combines security telemetry, detection engineering, threat intelligence and evidence-based investigation to identify, analyse and respond to security threats.

## Project Philosophy

**Vigilith observes continuously, detects intelligently, investigates with evidence and responds with precision.**

## Objectives

- Centralised security monitoring and log analysis.
- Custom detection engineering and validation.
- Endpoint and network threat monitoring.
- Threat intelligence integration and IOC enrichment.
- Incident investigation and digital forensics.
- AWS cloud security monitoring.
- Controlled incident response and automation.
- Security documentation, testing and reporting.

## Technology Stack

| Area | Technologies |
|---|---|
| SIEM | Wazuh |
| Operating Systems | Ubuntu Linux, Kali Linux |
| Network Monitoring | Wireshark, Suricata |
| Detection Engineering | Wazuh Rules, MITRE ATT&CK |
| Threat Intelligence | VirusTotal, AbuseIPDB, MISP |
| Cloud Security | AWS CloudTrail, GuardDuty, Security Hub |
| Incident Management | TheHive |
| Automation | Shuffle, Cortex |
| Version Control | Git, GitHub |

Technologies will be integrated progressively according to project requirements.

## Engineering Approach

Every capability follows a defined engineering lifecycle:

1. Requirements identification.
2. Architecture and threat modelling.
3. Implementation.
4. Controlled security testing.
5. Evidence collection and validation.
6. Documentation and continuous improvement.

## Planned Security Scenarios

- SSH brute-force attempts.
- Suspicious privilege escalation.
- Unauthorised account creation.
- Suspicious process execution.
- Network reconnaissance.
- Suspicious outbound connections.
- AWS credential compromise.
- Unusual cloud resource access.

These are planned laboratory scenarios, not claims of confirmed security incidents.

## Project Development Status

**Current Phase:** Phase 1 — Project Foundation

**Current Milestone:** Repository and engineering documentation.

Vigilith is under active development. Capabilities will only be marked complete after implementation and appropriate testing.

## Security and Responsible Testing

All offensive security testing will be conducted within authorised laboratory environments.

Credentials, private keys, sensitive logs, personal information and confidential infrastructure details must never be committed to this repository.

## Author

**Arowojebe Sheriffdeen Adekunle (Jebson)**

The Builder of Vigilith.

Vigilith is an independently developed security operations platform built to demonstrate practical expertise in cybersecurity, SOC operations, AWS cloud security, detection engineering and incident response.

## AWS Service Access Limitations

Practical integration with certain AWS security services is currently blocked by service-access restrictions encountered during development.

The following API requests returned `SubscriptionRequiredException`:

- **Amazon GuardDuty:** Detector-listing requests.
- **Amazon Inspector:** Findings-listing requests.

The underlying cause of these service-level responses has not been established. IAM permission checks were also investigated separately; an IAM permission issue should not be assumed to explain or resolve the subscription exception.

### Current Impact

- Practical GuardDuty and Inspector API integration is blocked pending resolution of AWS service access.
- Theoretical study and security-service design work have been completed.
- Wazuh synthetic event testing has been used to validate relevant detection-rule matching.
- Synthetic test results demonstrate rule-matching behaviour only; they do not establish successful live AWS event ingestion.
- Live integration with these services will remain unverified until actual AWS service access and event ingestion can be tested.

These restrictions are external development constraints. They do not, by themselves, establish a defect in Vigilith's detection architecture.
