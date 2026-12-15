# Repository agent instructions

## Agent development default

Treat agent instructions, skills, reference catalogs and documentation as content deliverables. Review changed content for correctness, valid syntax, references, provenance and privacy. Publish safe nonconflicting content without unrelated executable tests or full-corpus audits. Test actual executable tools and schemas when changed; preserve security checks and independently maintain generated catalogs. Distinguish content readiness from runtime verification.

## Functional agent testing (owner directive, 2026-12-15)

Agent testing is the default functional verification for agent-based work. For new agents or meaningful changes to behavior, prompts, skills, decision systems, and integrations, run bounded representative scenarios using the actual current documents and an authorized model/harness. Test representative tasks that exercise the changed skill. Define expected outcomes and critical constraints first, evaluate observed outputs, record the source revision, model/harness, scenario and pass/fail/not-run evidence in existing project logs, repair the responsible source, and retest. Include relevant failure/recovery and regression cases. Run broader scenarios periodically through existing authorized development sessions. Ordinary document edits require only changed-record review; never require unrelated CI, a full agent suite, or automatic PR testing. If a test route is unavailable, record the exact limitation, continue safe independent work, and do not claim behavior verified. Keep private data, live state, budgets, permissions, security, software tests and real-output acceptance protected. Apply this rule in all new and resumed sessions.
