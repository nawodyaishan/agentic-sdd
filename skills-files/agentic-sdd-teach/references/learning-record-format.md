# Learning record format

A learning record is a small decision record about the user's learning. It is not a lesson summary and not an activity log.

## When to write one

- the user demonstrated a capability through practice;
- the user supplied attributed prior knowledge that changes what to teach next;
- a misconception was corrected;
- the mission changed with the user's confirmation.

## Shape

```markdown
# NNNN — <what was established>

- Date: <YYYY-MM-DD>
- Status: active | superseded by NNNN

## Established
One or two sentences describing what the user can now do or explain, in observable terms.

## Evidence
What the user did or said that shows it: the exercise result, the recall, the correction they made. Not "the lesson covered it".

## Implications
What this unlocks next, and what still needs spacing or more practice.

## Supersedes
Optional: an earlier record this corrects, and why.
```

## Rules

- Use the next unused four-digit prefix; never renumber or overwrite an existing record.
- Record demonstrated understanding, not coverage, attendance or effort.
- Keep uncertainty: "with a hint" or "after one correction" differs from "independently".
- Mark supersession in the new record and in the old record's status.
- Keep credentials, personal data and raw session traces out of the record.
