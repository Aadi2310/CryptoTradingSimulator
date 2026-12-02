# Implementation decisions

This file records choices made where the technical specification leaves room for interpretation. Add an entry when a new implementation decision is made.

| Area | Decision | Reason |
| --- | --- | --- |
| Package root | `com.example.cryptosim` | Matches the spec's suggested base package. |
| Local service credentials | Compose supplies local-only database defaults | Allows a fresh local development stack without committing a production secret. Override these values outside local development. |
| Current scope | Scaffold, schema, runtime configuration, docs, and REST examples only | The request is to establish a foundation for continued work; feature behavior is left for the staged milestones. |
| Dependencies | Versions are pinned in `pom.xml` and Maven's Spring Boot parent | Provides repeatable builds while the feature modules are developed. |
