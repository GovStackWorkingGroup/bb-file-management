---
title: Scope
---

# Scope

## Subject and applicability

This document specifies the Document Management Building Block, a software component that stores the documents and files of government services and administrations, keeps their metadata and versions, controls who may reach them and, when the software solution claims the extensions, supports collaborative editing of Working Documents and the management of Records Documents.

It is applicable to any software solution claiming conformance to `govstack:spec:bb:dms`.

The specification is divided into three modules: the File Management core and two extensions. A conformant software solution meets the File Management core. Once published, it may also claim one or both of these extensions, and then meets every requirement of each extension it claims:

- Working Document Collaboration: editing Working Documents at the same time in a browser and on synchronised devices, with guests and partner organisations, and seeing who changed what.
- Records Management: managing Records Documents from declaration through predefined processes, finalization, classification and retention to disposition or archival transfer, with a complete audit trail.

Both extensions are `DRAFT` and cannot be claimed yet.

## Relationships

This document extends `govstack:spec:cfr`. A conformant software solution meets the requirements of both.

## Covered

**File Management core**

- **File Storage**: storing Files under stable identifiers, Versions, Containers owned by organisational units, recoverable deletion and export as a documented package
- **Metadata and Search**: system and custom metadata, search by metadata and content, data subject links and erasure
- **Access Control**: permissions for users, groups, service identities and organisational roles, applied the same way on every access channel, and a sensitivity classification
- **File Sharing**: download and upload links, their revocation, and redacted copies
- **Integration and Events**: File events, rules on entering a Container, WebDAV access
- **Usage Reporting**: storage, activity and refused-access reports

**Working Document Collaboration extension**

- **Collaborative Editing**: creating, co-editing, previewing, synchronising and sharing Working Documents, including federated sharing through Open Cloud Mesh
- **Collaboration History**: the history of changes to Working Documents shown to their collaborators

**Records Management extension**

- **Records Capture**: declaring records, document types, record states, integrity of finalized Versions, signatures and archival renditions
- **Records Processes**: predefined edit, review, approve and sign steps in series and in parallel, up to finalization
- **Classification and Retention**: classification schemes, retention schedules, legal holds and authorised disposition
- **Archival Preservation**: organisational archive, integrity checks, format risk reports and transfer packages for an archive
- **Records Audit Trail**: the complete, tamper-evident activity trail of Records Documents
- **Inter-agency Document Exchange**: this Building Block's side of the exchange of records between administrations through the Information Mediator
- **Issued Document Access**: this Building Block's side of access to issued documents for document wallets

## Not covered

| Excluded | Owned by |
|---|---|
| Authentication, identity proofing and token handling | `govstack:spec:bb:identity` and `govstack:spec:cfr` |
| Orchestration of processes across systems and Building Blocks | `govstack:spec:bb:workflow`, or another process engine |
| Creating and validating electronic signatures and seals | `govstack:spec:bb:e-signature` |
| Generating documents, such as certificates, from data | The service application |
| Publishing documents on public websites | A Content Management System Building Block |
| Notifying citizens by email or SMS | `govstack:spec:bb:messaging` |
| Structured registry data about persons, businesses or assets | `govstack:spec:bb:digital-registries` |
| Records of consent to process personal data | `govstack:spec:bb:consent` |
| Holding credentials for citizens; credential schemas; the requester gateway | `govstack:spec:bb:wallet` |
| Transport of exchanged documents between administrations | `govstack:spec:bb:information-mediator` |
| Operation of the central government archive | The adopting government's archive authority |
| Retention periods, classification schemes and the legal effect of a record | The adopting government |
| Hosting, backup, disaster recovery and capacity | `govstack:spec:cfr` and the deployment |
| Service applications that use the Building Block | The country's Digital Service System |

## Ownership

Owned by the Document Management Working Group
