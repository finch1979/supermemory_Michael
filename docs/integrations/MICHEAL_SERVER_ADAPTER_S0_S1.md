# Micheal Server ↔ Supermemory integration candidate (S0/S1)

**Status:** SPEC ONLY — no build, run, deployment, API call, or user-data ingestion.

**Owner direction (2026-12-19):** Develop `supermemory_Michael` independently and add a compatible provider adapter in `Micheal-server`. The private Server work request is tracked in `finch1979/Micheal-server` Issue #21. This document deliberately does not reproduce private Server configuration or internal details because **this repository is public**.

## Source contracts

- Pinned `main`: `60d66ae892cdb380d3a70aff2a82f391ac29bea8`. The repository's `AGENTS.md` governs current API behavior, not the older `CLAUDE.md`.
- V5 namespaces are in the URL path. For read-only v0: `POST /ns/{namespace}/search` (request JSON `{"query":"synthetic text","searchMode":"hybrid"}`), `POST /ns/{namespace}/profile`. Bearer authorization; SDK v5. Confirm real response/error schemas from pinned SDK/docs before implementation. Search may be asynchronous after writes; `system.status` / `system.dreamingStatus` are separate readiness fields.
- Self-hosted is documented at `http://127.0.0.1:6767` (or `localhost`). **Do not assume offline or fully private operation:** review LLM provider, embeddings, OCR/URL ingestion, telemetry and model downloads separately.

## Candidate deployment boundary

```text
Private Micheal Server (Python Gateway)
        |
        | disabled-by-default, typed read-only provider
        | explicit namespace authorization + bounded timeouts
        v
127.0.0.1:6767 (future optional local Supermemory instance)
        |
        +--- memory/profile/search indexes (local private data, NOT Git)
```

Keep Supermemory and Server as **separate Git repositories**; do not copy this full monorepo into Server. Initial implementation is **mock-only**. No local listener, real provider key, hosted requests, real data, file upload or auto-sync until separately approved.

## S0/S1 work (candidate)

1. In an isolated worktree on `feature/micheal-server-integration-v0`, audit v5 authentication, API contract, errors, self-host setup and network/provider/telemetry implications from the pinned repo and docs.
2. Add only synthetic API contract fixtures, compatibility docs or mocks required for a future Python adapter. No substantive engine changes without a separate review.
3. Coordinate with Server-side provider development via private Issue #21; do not transfer private user contents into this public repository.
4. Tests should prove namespace isolation, auth failure safety, non-leaking diagnostics, malformed responses, offline availability and no real HTTP by default. Record exact SHA and test results in Draft PR.
5. **HOLD** on any real ingestion, persistence, AI extraction, bulk indexing, provider activation, service/port or schedule changes.

## Agent rules

DP owns implementation; Hermes independently audits privacy/contract, both through independent branches/PRs; do not assume active local agent execution. Keep this repo's AGENTS.md policy: Bun 1.3.6, `bun.lock`, no publish workflow or package version edits, and do **not** run the root postbuild/Sentry-upload hook. No user secrets in commits, fixtures or GitHub discussion. Stop after candidate acceptance evidence, awaiting approval for live testing.
