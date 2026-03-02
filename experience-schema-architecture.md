# Experience Schema Architecture

## Scope and ownership
- Domain: `experience`
- Team: `schema`
- Product: `experience_schema`
- Source of truth for runtime experience schema contracts consumed by publishing and runtime clients.

## Responsibilities
- Define and version canonical runtime schema payload shape.
- Keep schema-publish contracts stable and explicit.
- Keep browse/play API contract fields compatible with gateway and client expectations.
- Document contract boundaries so metadata systems stay decoupled from runtime schema.

## Explicit non-goals
- No ownership of discovery presentation lifecycle (tile art, screenshots, browse descriptions).
- No ownership of edge/gateway transport policy.
- No client UX workflow ownership beyond contract definitions.

## System boundaries
- Inbound producers:
  - `publishing_tools`
  - internal creator/editor workflows
- Outbound consumers:
  - `backend-experience-publishing`
  - discovery and play bootstrap surfaces
  - world/client runtimes via publish artifacts

## Canonical contracts
- [Experience Schema Publish Contract](experience-schema-publish-contract)
- [Anonymous Browse/Play Contract v1](anonymous-browse-play-contract-v1)

## Operational expectations
- Contract changes must be versioned and documented before rollout.
- Contract breaking changes require parallel compatibility path and migration notes.
- New metadata fields must be routed through metadata services, not schema publish payloads.
