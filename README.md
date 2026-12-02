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

## AWS Security Integration Status and Account Access Limitations

Vigilith includes an AWS cloud security monitoring component designed to provide visibility into cloud activity, security events, and potential threats across AWS environments.

During Module 3 development, practical implementation and integration were carried out using the AWS services accessible to the development account.

### Successfully Implemented

The following AWS services received practical implementation:

- **AWS CloudTrail:** Configured for AWS account activity logging and audit visibility.
- **Amazon CloudWatch:** Used for cloud monitoring and log visibility.

CloudTrail log collection was also configured for Wazuh integration, providing a foundation for centralised cloud security monitoring.

### AWS Services Restricted by Account Access

Attempts to practically access and implement several additional AWS security services encountered subscription-related access errors.

Affected services include:

- **Amazon GuardDuty:** Threat detection and security findings.
- **Amazon Macie:** Sensitive data discovery and data security monitoring.
- **Amazon Inspector:** Vulnerability and exposure assessment.
- **AWS Security Hub:** Centralised security findings and security posture management.
- **Other affected AWS security services:** Subject to the same account/service access restrictions encountered during development.

API requests to the affected services returned subscription-related exceptions, including `SubscriptionRequiredException`.

These responses indicate that the development account currently lacks the required service access or subscription entitlement for the affected services. The restrictions are not treated as ordinary IAM permission errors, and granting additional IAM permissions alone is not assumed to resolve them.

### Development Impact

The access restrictions prevent further practical implementation and live integration of the affected services within the current AWS account.

The following distinctions apply:

- Theoretical study and security architecture coverage for the affected services have been completed.
- Practical CloudTrail and CloudWatch implementation has been completed.
- Wazuh synthetic event testing has been used to validate relevant detection-rule behaviour.
- Synthetic testing does not constitute live ingestion of GuardDuty, Inspector, Macie or Security Hub findings.
- Live integration with the restricted services remains unimplemented and unverified.

### Project Status

The AWS access restrictions are an external development constraint affecting the scope of practical cloud security integration.

They do not represent a completed integration, nor do they establish a defect in Vigilith's detection architecture.

Further implementation of the affected AWS security services is deferred until the necessary account access and service entitlements become available.

Vigilith's development will continue with the components and capabilities that can be implemented and validated within the available environment.
