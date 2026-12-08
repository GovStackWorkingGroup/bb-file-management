---
title: Open questions
---

# Open questions

## Relating to Specification Framework

- [ ] Mutability: v0.7 proposes a value for every requirement: `IMMUTABLE` for 14 guarantees of identity, integrity and evidence (such as STO-3, REC-5, ACT-5), `REPLACEABLE` for 15 requirements that name a format, protocol or algorithm (such as STO-10, RET-13, INT-5), and `EXTENSIBLE` for the other 113. Does the Working Group agree?
- [ ] Specification maturity: the chapter *Specification Maturity* (branch `feat/maturity_conformance`) still names the folder `requirements/` and declares extensions in `metadata.yml`, which the development branch replaced with `modules/`. v0.7 follows the development branch and declares `maturity: 1`.
- [ ] Issued Document Access: should it become an extension of its own that requires the Records Management extension, once its REQUIRED requirements are agreed? An extension without a REQUIRED requirement guarantees nothing.
- [ ] Interaction type of synchronisation clients (WRK-5): `USER_INTERFACE`, as drafted, or a client protocol?

## Content

- [ ] Identifier scope (STO-1): is the identifier unique within the deployment and never reassigned, and does every File sit in a Container, as STO-9 and STO-10 assume? Parked for the Working Group in the review of the File Management core.
- [ ] Service API strategy: define a GovStack REST API that candidates reach through adapters, or adopt a WebDAV profile for the File Management core (INT-5)?
- [ ] Process cancellation: when a records process is cancelled, does the Document return to Working Document, stay a Records Document in process, or become a finalized record of the cancelled attempt?
- [ ] Amendment model: does amending a record add a new Version to the same record (REC-6 as drafted), or create a new record that supersedes and links to the old one?
- [ ] Process definitions: who may define records processes, and does a changed definition apply to Records Documents already in process or only to new ones?
- [ ] Erasure versus retention: when a data subject requests erasure of a Records Document under retention (MET-17), which rule wins, and how is the decision recorded? Is pseudonymisation, now an alternative to purging in MET-17, the answer?
- [ ] Pseudonymisation (MET-17): who chooses between purging and pseudonymisation, the caller in each request (as drafted) or a configuration, and may a software solution offer only one of the two?
- [ ] Generated documents: when a service generates a certificate PDF, is storing it as a Records Document the service's choice, or should the specification recommend it?
- [ ] Document exchange: which envelope specification should XCH-1 and XCH-2 refer to, beyond document exchange over Information Mediator/X-Road?
- [ ] Documents as code: should a future version require that documents can be stored as declarative source with a separate rendering?

## Answered

- [x] Static File to Working Document: a Static File can be opened for co-editing without making a copy; it then becomes a Working Document under the same identifier. Recorded in the terminology (Static File, Working Document) and in the introduction of the Working Document Collaboration extension (v0.7).
