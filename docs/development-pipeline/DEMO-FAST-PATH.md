# Hosted Hotel delivery timings

**Derived:** For a ten-minute hosted presentation, show [intake and manual triage](SHOWCASE.md#5-sync-and-manually-triage-the-issue) live, and have a completed hosted example ready for stages that exceed the meeting time. Label recorded evidence as recorded rather than claiming the new request has deployed.

## Timing baseline

**Sourced:** GitHub Actions run metadata sampled on 2026-12-10. Ranges are observed elapsed times from `run_started_at` to `updated_at` (rounded), not queue time, targets, or one trace. Failed and skipped runs are labeled; these are not throughput guarantees. The local source base used to collect them was `d08843333e5e1370130ee91803bdb5e3100e8b0a`.

| Workflow | Observed time | What matters for the demo |
|---|---:|---|
| Agentic intake | 16-39 s once started | Five-minute cron is not an immediate trigger. Existing targeted dispatch can avoid the cron wait when deliberately running a hosted demo. |
| Copilot setup steps | 21 s | Manual sample; not proof of cloud-agent PR turnaround. |
| Hotel code review | 2:53-5:28 | [One run](https://github.com/cihanduruer/agentic-development/actions/runs/39614314351) waited 309 s for exact-head review. |
| PR validation | 2:42 regular PR success; 10:01 trusted dispatch success | [Trusted dispatch](https://github.com/cihanduruer/agentic-development/actions/runs/39607640929) spent 192 s on SQL source mutations, 106 s on SQL evidence mutations, 37 s on SQL integration, and 74 s testing the QA evidence script. |
| Hotel browser evidence | 3:00-3:52 | Runs separately; not required for the local rehearsal. |
| QA evidence | 10:20-15:38 in sampled failures | [One run](https://github.com/cihanduruer/agentic-development/actions/runs/39615140703) spent 607 s resolving trusted provenance before failing. An 8 s skipped-job path is not a QA pass. |
| Deploy development | 3:48-9:54 in sampled failures | [One run](https://github.com/cihanduruer/agentic-development/actions/runs/39594002721) spent 101 s configuring the API, 146 s proving SQL-backed readiness, 47 s deploying the API, and 41 s deploying the web. |
| Sync development lifecycle | 12-23 s | Runs after deployment; not on the local preview path. |
| Release proposal | 1-10 s skipped | Not a measurement of a successful release build. |
| Deploy production | 28:56 in one failed run | Not part of the demo. |
| Diagnose development SQL permissions | 69-77 s | Separate operator diagnostic. |
| Deploy Knowledge MCP | No run returned in sample | Separate deployment. |
| Grounded evaluation | No run returned in sample | Separate manual evaluation. |

For fresh hosted timings use `gh run list --workflow <workflow> --limit 3` and `gh run view <run-id> --json jobs`. Do not add these samples together to claim an end-to-end duration. Cloud coding time was not established by this sample.

## Markdown adoption

[Hotel demo timing](../../.github/workflows/hotel-demo-timing.md) is an optional hosted GitHub Agentic Workflow pilot. It reads run metadata and writes an advisory summary, not a check, PR, approval, or deployment. Compile with `gh extension install github/gh-aw --pin v1.4.8` followed by `gh aw compile hotel-demo-timing --strict`. The generated lock must be reviewed with its Markdown source. The workflow requires the configured Copilot engine and model and does not participate in intake or release.

Keep the existing workflow names, files, and deterministic trust checks until there is a tested replacement. Setup is a GitHub integration contract; build, browser smoke, SQL diagnostics, evaluation, deployment, and lifecycle synchronization are deterministic work. Intake may gain a targeted event source, but the canonical Boards ID and idempotent assignment must remain enforced by code. Review and QA summaries may use Markdown, while exact-revision validation, approval, and deployment authorization must still be enforced outside the model. The first hosted speedups to investigate are event-driven intake, earlier trusted validation with reused immutable build evidence, and a separate preprovisioned, isolated preview environment. This pilot does not enable any of those hosted changes.