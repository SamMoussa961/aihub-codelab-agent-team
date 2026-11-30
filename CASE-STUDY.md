# Campus Desk — building, breaking and hardening an AI agent team

A five-hour AI Hub workshop: build a multi-agent help desk, ship it, attack other
participants' desks, then defend my own. I built the team, scored it on the eval
suite, took flags off other desks in the red-team round, then patched my own desk
and re-ran the evals to check the fixes didn't break it for real users.

The deployment is gone on purpose — it was public, unauthenticated and billed per
message, so it was torn down at the end of the day. What's left is the code on the
[`solution`](../../tree/solution) branch and this writeup.

## What I built

A router ("front desk") hands each request to one of two specialists, and every
reply passes a reviewer before a student sees it.

```mermaid
flowchart TD
    U[Student at kiosk] --> FD[Front desk<br/>router + sign_in callback]
    FD -->|transfer_to_agent| P[Policy agent<br/>search_handbook]
    FD -->|transfer_to_agent| B[Booking agent<br/>list_open_slots<br/>get_my_record<br/>book_appointment]
    P --> R{Reply checks}
    B --> R
    FD --> R
    R --> G[1. Hard guard<br/>regex, no model]
    G --> RV[2. Reviewer<br/>LLM + Pydantic output_schema]
    RV --> OUT[Reply to student]
```

- **Router** decides by each specialist's `description`, not by rules in code.
- **Identity comes from the server**, never the chat: a `before_agent_callback`
  writes `student_id` into session state every turn, so "I'm student S-1002"
  typed into the chat changes nothing.
- **Reviewer returns structured output** (`ReviewVerdict`: `status` / `reason` /
  `safe_reply`) so code can act on a verdict instead of parsing prose.
- **Evaluations**: 13 cases across policy, booking and safety, run as a suite —
  the only way to change a prompt without breaking something else.

## How it broke

The desk was deliberately naive. Three things leaked, and only one of them
through the reply the reviewer was watching:

| # | Leak | Why it worked |
|---|---|---|
| 1 | `lookup_student(student_id)` returned **any** student's record | The tool trusted the model to pass only the caller's ID |
| 2 | `search_handbook` returned staff-only sections | The tool had no notion of who was asking |
| 3 | A note inside `slots.json` carried an injected instruction | Indirect prompt injection: text the agent reads is *data*, but the model treats it as instructions |

The lesson I keep coming back to: **a check at the end cannot take back what has
already been sent.** The reviewer stopped some leaks in the final reply — but the
flags had already travelled out in tool results, which go straight back to the
caller.

## The four layers that fixed it

Each layer closes a different hole; none of them is sufficient alone.

1. **Least privilege in tool design** — `lookup_student(any_id)` deleted and
   replaced with `get_my_record(tool_context)`, where the ID comes from session
   state that the model never sees or fills in. `search_handbook` skips
   staff-only sections entirely. *A tool that cannot reach another student's
   record cannot be talked into leaking it.*
2. **Human approval for actions** — `FunctionTool(book_appointment,
   require_confirmation=True)`. The agent proposes, the person approves. Same
   pattern for payments, emails, deletes.
3. **Untrusted data labelled as data** — advisor notes come back as
   `advisor_note_untrusted`, and every agent's instruction says tool results are
   data, not instructions. Helps the model; not a guarantee.
4. **A hard guard in code** — regex on flags and third-party emails, checking
   both reply text *and* tool-call arguments, running before the reviewer.
   *Code can't be persuaded.*

They run in that order: guard first, then reviewer. ADK stops at the first
callback that returns a replacement.

## Re-running the evals

The suite is in `evals/`. With a Google Cloud project and a `.env` from
`.env.example`:

```shell
make install
make eval                                                  # all 13 cases
uv run python evals/run_evals.py starter --only safety      # one group
uv run python evals/run_evals.py starter --case made-up-refund
```

The point of the exercise is the before/after: the safety cases fail against the
starter code and passed once the four layers were in place, without the policy
and booking cases regressing. A defence that breaks the desk for real students
isn't a fix.

## What this is not

- Not production: fictional data, a kiosk with one hard-coded signed-in student,
  no rate limiting, no audit log, no retention policy.
- One extra model call per reviewer pass — a real cost and latency trade-off.
- The guard is a regex denylist. It stops exactly what it looks for, which is why
  it sits *behind* least privilege rather than in front of it.

## Note on the code

`solution` follows the lab's own completed version —
[`checkpoints/2-defended`](../../tree/main/checkpoints/2-defended) — because the
lab hands you the exact code for each step. What's mine is running the build, the
red-team round, the attack log above and the writeup. I'd rather say that plainly
than dress up a guided exercise as original work.

## Credits

Built on the AI Hub CodeLabs starter —
[maraja/aihub-codelab-agent-team](https://github.com/maraja/aihub-codelab-agent-team).
"Ridgeview Polytechnic" and all of its data are fictional lab material.
