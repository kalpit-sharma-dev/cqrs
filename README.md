# cqrs

[CQRS architecture](CQRS-Complete-Architecture.md) is the full system: every workload, the general-query path, and the payment path. The picture is [CQRS-Complete-Architecture.svg](CQRS-Complete-Architecture.svg). The mermaid source is in the markdown.

[Scale and control validation](CQRS-Scale-Security-Validation.md) checks that design at 5 crore customers and 2 crore daily logins, including the Mobile Banking and Net Banking plug-in, RBAC, network, and the RBI controls the design is built to support. HLD v1.4 holds the binding numbers.

[Scope workbook guide](CQRS-Scope-PDF-Guide.md) reviews the CQR planning sheet against the concept note and this branch: what to keep, what to rewrite, and the rows the missing tabs still need.

[Developer implementation plan](CQRS-Developer-Implementation-Plan.md) is the Go build sequence for 5 lakh queries a day: slices, pull requests, the agent shape, and the release gate. Every service is a Go binary.

[Ask Now](Ask-Now-General-Query.md) is the agentic RAG for a general query inside that system.
