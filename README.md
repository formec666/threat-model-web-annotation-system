# Threat Model – Web Annotation System (STRIDE)

## Overview
This repository contains a simplified STRIDE-based threat model of a web annotation system focusing on application security and data integrity.

The system is designed for domain experts to annotate image data, which can later be used for analysis or machine learning support. The goal of this project is to demonstrate practical threat modeling and security thinking in a realistic application scenario.

---

## Context
This threat model is based on an abstracted version of a system developed as part of my bachelor's thesis.
The focus is on identifying security risks in systems handling expert-generated data.
The repository will be extended with additional analysis and improvements.

---

## System Description
The system is a web application that allows authenticated users (domain experts working in sensitive or regulated environments) to:

- access image datasets
- annotate and label data
- store results for further processing

The application follows a typical client-server architecture.

---

## Assets
Key assets identified in the system:

- User accounts (sensitive expert identities)
- Annotation data
- Image dataset
- Application backend
- Audit logs

---

## Threat Model (STRIDE)

| Category | Threat | Impact | Mitigation |
|----------|--------|--------|------------|
| **Spoofing** | Attacker impersonates expert user | Unauthorized annotations, data corruption | Strong authentication, possibly using expert instutions' own SSO, MFA |
| **Tampering** | Modification of annotations or dataset | Corrupted data, unreliable outputs | Integrity checks, versioning, user supervision |
| **Repudiation** | User denies performing an action | Loss of accountability | Audit logs, timestamps |
| **Information Disclosure** | Leakage of user identity or data, especially  | Privacy and legal risks | Encryption, access control |
| **Denial of Service** | System unavailable to users | Interrupted workflow | Monitoring, rate limiting |
| **Elevation of Privilege** | User gains higher permissions | Unauthorized access to data | Proper authorization checks |

---

## Key Risks
The most significant risks identified:

- Exposure of sensitive user information (Information Disclosure)
- Compromise of expert accounts (Spoofing)
- Manipulation of annotation data (Tampering)

---

## Mitigations Summary
To reduce the identified risks, the following measures are recommended:

- Enforce strong authentication (preferably MFA)
- Implement role-based access control (RBAC)
- Maintain detailed audit logs
- Protect data in transit and at rest
- Regularly review access permissions

---

## Notes
This is a simplified threat model created for educational purposes.  
The system description is intentionally generalized and does not reflect any specific real-world implementation.

---

## Future Improvements
- Add Data Flow Diagram (DFD)
- Expand threat scenarios
- Include risk scoring methodology (e.g., DREAD)
