# AGENTS.md — info866/ai-sanbou-agent-base

<!-- info866-shared-agent-policy:start -->
## Shared AI workflow (maintainer policy)
For authorized owner work, use the current owner-managed common AI operating policy and evaluated learning guidance from the already-authorized agent configuration at non-trivial task start/resume; reuse it once per task. Public contributors need no private access. Work within explicit scope; reuse existing assets; prioritize minimal, independently verifiable delivery, necessary permissions, safety, independent checks and real read-back. Reuse successful procedures, consolidate obsolete guidance and compare quality and actual cost before adopting improvements. Do not claim unverified results or bypass holds. No GitHub Actions under current owner direction. Initialize AGENTS.md and CLAUDE.md before implementing an authorized new repo. Keep public and private data/configuration separate.
<!-- info866-shared-agent-policy:end -->


Bootstrapped by `info866/brain` scripts/brain_bootstrap.sh.

## Before non-trivial work, call Brain Router once

Non-trivial = new feature, refactor across 2+ files, bug fix, anything in
`scripts/calendar_secretary/` (if present), API / MCP / RAG changes.

Exempt = README typo, 1-line fix the user pinpointed, format-only changes.

For non-trivial work, **make ONE call** through the canonical Brain MCP:

```
issue_rag_briefing(owner="info866", repo="ai-sanbou-agent-base")
```

Do not use the legacy HTTP/OpenAPI Custom GPT route. All agents use the same
`~/workspace/brain/mcp/server.py` implementation.

Returned bundle: `project_context` + `recent_lessons` + `active_failures`
+ `acceptance_summary`. Read once, factor into your plan, then start work.

If `active_failures` is non-empty, address those constraints first.
Before finalizing any completion report, also call
`issue_rag_audit_report(repo="info866/ai-sanbou-agent-base", report_text=...)` with the draft.

## 4-piece protocol (mandatory for any bug discovered + fixed)

1. Create GitHub Issue (`gh issue create --repo info866/ai-sanbou-agent-base --label bug`)
2. Record in `reports/issue_rag_incidents.md` (or this repo's incident log)
3. Commit + push the fix + the record
4. Close the Issue with a comment referencing the fix commit

## Token / secret hygiene before every commit

Abort if the staged diff matches:
```
gho_[A-Za-z0-9]{30,}  ghp_[A-Za-z0-9]{30,}  cfut_[A-Za-z0-9]{30,}
sk-[A-Za-z0-9_-]{20,}  x-api-key:\s*[A-Za-z0-9_-]{20,}
```
