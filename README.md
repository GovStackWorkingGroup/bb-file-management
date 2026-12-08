# Document Management Building Block — specification draft v0.7

This branch holds a of the GovStack Document Management Building Block (working name `govstack:spec:bb:dms`, formerly File Management System). The specification is at specification maturity 1 (functional scope): it has no API contract yet.

## What is where

```sh
.
├── README.md
├── CHANGELOG.md
├── metadata.yml                  # name, URN, maturity, capabilities
├── authors.yml
├── toc.yml
├── introduction
│   ├── purpose.md                # Value, capabilities, place in larger systems
│   ├── scope.md                  # Subject, conformance, relationships, covered, not covered
│   ├── technical_overview.md     # Market assessment, core and extensions, conformance claims, capabilities
│   ├── terminology.yml
│   └── references.md
├── modules
│   ├── core                                  # File Management
│   │   ├── introduction.md                   # what the core guarantees, use cases, functionalities, actors, interfaces
│   │   └── functionalities
│   │       ├── file-storage.md
│   │       ├── metadata-and-search.md
│   │       ├── access-control.md
│   │       ├── file-sharing.md
│   │       ├── integration-and-events.md
│   │       └── usage-reporting.md
│   └── extensions
│       ├── working-document-collaboration
│       │   ├── introduction.md               # extension declaration in the front matter
│       │   └── functionalities
│       │       ├── collaborative-editing.md
│       │       └── collaboration-history.md
│       └── records-management
│           ├── introduction.md
│           └── functionalities
│               ├── records-capture.md
│               ├── records-processes.md
│               ├── classification-and-retention.md
│               ├── archival-preservation.md
│               ├── records-audit-trail.md
│               ├── document-exchange.md
│               └── issued-documents.md
└── resources
    ├── reference-software.md
    └── open-questions.md
```

## Conventions

- **Requirement numbers.** All requirements are `DRAFT` with an empty `id`. The working label (STO-1, MET-1, …) is kept as a YAML comment above each requirement.
- **Classifiers.** Every requirement carries `level`, `observability`, `mutability` and `interaction`. The `mutability` values are a proposal for the Working Group's review.
- **Functionality files.** The front matter holds `title`, `description`, `realises`, `conformance`, `extension` (in an extension only) and `requirements`. The body has an *Introduction* and, where useful, *Workflows*.
- **No software product names in the introduction.** Reference software is listed in `resources/reference-software.md`.
- **Not yet written.** The Service API contract (`resources/api.yml`), with the `api_operation_id` fields, belongs to specification maturity 2; test scenarios and the `test` fields to maturity 3.
