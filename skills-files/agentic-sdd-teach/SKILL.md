---
name: agentic-sdd-teach
description: Teach an explicitly requested concept with a focused explanation, or run a separately agreed learning workspace with sourced HTML lessons, references and learning records.
disable-model-invocation: true
---

# Agentic SDD Teach

Read the [lightweight branch authority](../agentic-sdd-router/references/lightweight-authority.md) once per unchanged context; it bounds this invocation's effects. Read the full [shared policy](../agentic-sdd-router/references/workflow-policy.md) only if the request becomes feature drafting, implementation, review or another workflow-state change. Teaching is a separate requested activity, not feature
approval, batch execution or permission to create learning files.

## Lightweight default

Reuse the user's stated learning question and relevant known context. Give a
short explanation and one useful example or practice question; invite feedback
and adjust to demonstrated understanding. Investigate version-sensitive facts
through permitted sources, attributing uncertainty instead of guessing.
Do not force an interview, create lesson files/assets, launch a browser, contact
communities or advance the feature. Return to execution only within actual
authority, not because the lesson ended.

## Persistent learning workspace — only when explicitly requested

Read [learning workspace guidance](references/learning-workspace.md) before the first write, then the format reference for each artifact you produce:

- [mission format](references/mission-format.md)
- [resources format](references/resources-format.md)
- [lesson format](references/lesson-format.md)
- [learning record format](references/learning-record-format.md)

Agree the workspace root, the learning goal and the permitted artifacts before writing. A repository workspace lives at `docs/learning/<topic>/` and nowhere else; a standalone directory outside the repository is also valid. A feature checkout is not automatically converted into a course, and teaching files never enter `specs/`, approval records, task ledgers or another skill's tree.

Teach from inspected sources, not recalled generalities. Keep the workspace small and current: a confirmed `MISSION.md`, vetted `RESOURCES.md`, short `lessons/*.html`, durable `reference/*.html`, ADR-style `learning-records/*.md`, reusable `assets/` and a preferences-only `NOTES.md`. Choose the next lesson from the mission and demonstrated learning, not from a fixed syllabus.

## Teaching rules

- Cite the source behind every factual claim; name one primary source per lesson and mark what you could not verify.
- Prefer long-term retention over in-the-moment fluency: recall from memory, spaced review, and interleaved practice for skills only.
- Keep knowledge acquisition free of unnecessary difficulty; make skill practice effortful, with immediate feedback.
- One lesson teaches one tightly scoped thing the user can use, with a practice step and a feedback loop.
- Build reusable assets before repeating markup, and link every lesson to the shared stylesheet.
- Treat a mission change as a decision: confirm it with the user and record why it changed.
- Communities are pointers only. Contacting anyone, joining a group or posting work needs separate permission.

## Boundaries

- No automatic delegation, background research or model spawning from this skill.
- Browser launch, external sharing and additional research follow the invoking mode's permissions; never assume them.
- Lessons and assets are static local files: no remote scripts, styles, fonts or images, and no lesson-initiated network calls.
- Preserve existing workspace files, never overwrite a record and create directories lazily.
- If the request becomes feature drafting, implementation, review or approval, stop teaching and return to the router.

## Completion

Finish with what was taught, evidence and remaining uncertainty, the paths written, and the user's next learning choice. Teaching records never become a second feature-state ledger.

Adaptation: [source and license](../agentic-sdd-router/references/matt-pocock-notice.md).
