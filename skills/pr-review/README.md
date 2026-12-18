# pr-review

**Independent, read-only GitHub pull request reviews for Codex · v2.0**

Give Codex a PR URL. It reviews the current commit against its merge base, looks for counterexamples in production code, and checks what CI actually ran. You get an **English review report** and one **English implementation prompt** you can hand to the implementer.

The skill works across projects. Its [technical checklist](references/checks.md) goes particularly deep on robotics, teleoperation, data collection, and downstream data integrity.

## Quick start

After installation, replace the example URL with your PR and send this in Codex.

```text
$pr-review https://github.com/OWNER/REPO/pull/123
```

With implicit invocation enabled, a bare PR link or its **Files changed** URL can also trigger the skill. For a follow-up, keep the previous report in context or attach it so Codex can match finding IDs.

```text
Review https://github.com/OWNER/REPO/pull/123 again.
Verify that the fix for F-001 works across all groups and input orders.
```

A follow-up checks the fix and reviews the entire current PR for new regressions.

## How review works

| Mode | What happens |
| --- | --- |
| Independent pair | When delegation is available and permitted, two agents review the same snapshot. The second starts with a fresh context. Both record their assessments before comparing findings. |
| Single reviewer | If the second review is unavailable or incomplete, the primary agent runs all eight passes and reports the limitation. |

The reviewers resolve disagreements with source evidence or a reproduction that distinguishes competing explanations. The report flags unresolved risks and decisions that need human judgement. By default, the reviewer can run up to **three additional verification rounds** and stops early when further checks add no evidence.

### Eight review passes

| Pass | Example question |
| --- | --- |
| 1. Requirements and architecture | Which acceptance criteria have no implementation or meaningful test? |
| 2. Production flow | Can the recorder capture an observation before the operator sees the prompt? |
| 3. State and failure recovery | After a timeout on the last episode, which counters advance and which IDs change? |
| 4. Data integrity | Can the same episode appear in two chains even if each chain is internally unique? |
| 5. Compatibility and integration | Can an existing consumer read the new metadata and historical recordings? |
| 6. Tests and documentation | Does CI exercise the real controller mapping described in the operator guide? |
| 7. Adversarial challenge | Do the implementation and its tests share the same faulty assumption? |
| 8. False positive checks | Does upstream validation make the suspected failure unreachable? |

## Reading the report

Each confirmed finding includes a severity from **P0** (critical) to **P3** (minor), source location, root cause, reproduction scenario, expected and actual behaviour, impact, evidence, confidence, minimal fix, and regression test. The report separates executed checks from source inspection and missing validation.

Three independent decisions use `YES`, `CONDITIONAL`, or `NO`.

| Decision | What matters |
| --- | --- |
| Ready for human review | Is the implementation coherent and sufficiently verified for a useful review? |
| Ready for merge | Are blocking defects resolved, required checks passing, and essential contracts covered? |
| Ready for production | Are deployment prerequisites, integrations, and required physical trials verified? |

### Example re-review

Illustrative excerpt from a fictional PR. The contract allows each episode ID at most once in the final dataset.

> **F-001 · P1 · Partially fixed** — `select.py:5`
>
> The fix removes duplicates within each group. The key `(episode_id, group)` still allows the same episode to appear in multiple groups.
>
> Given `(E1, A, 1)`, `(E1, B, 2)`, and `(E1, C, 3)`, the selector returns three records for E1 instead of at most one. This inflates the reported number of unique episodes.
>
> **Ready for merge — NO.** Test all six input permutations and assert that each episode ID appears at most once across the entire output.

The corresponding implementation prompt might read as follows.

```text
Review https://github.com/OWNER/REPO/pull/123 on fix/selection at <reviewed SHA>.
Fix F-001 by reconciling copies across groups before selection. Follow the
existing conflict policy. Preserve distinct retakes and previous fixes.
Test conflicting groups and positions in both pair orders and all six
permutations of three copies. Assert global uniqueness on the final output.
Report actual test results. Avoid unrelated changes. Do not commit, push,
merge, or resolve review threads without explicit approval.
```

If no actionable defects are confirmed, the prompt requests verification only.

## Requirements and boundaries

- Use a Codex environment with skills support and read access to the PR and repository. Private repositories need authorised access. Missing CI logs, comments, dependencies, or hardware evidence limit what the reviewer can verify.
- The skill has no required second CLI or pinned model. Running project checks requires the project's own tools and dependencies.
- **Read-only by default.** The reviewer can run safe isolated tests and temporary reproductions. It leaves production code, documentation, GitHub discussions, and branches untouched. It never operates hardware or deploys during review.

## Install for Codex

On macOS or Linux, run these commands from a directory where you want to keep the clone. The link makes the skill available across projects for the current user.

```sh
git clone https://github.com/gmTal/agent-skills.git &&
mkdir -p "$HOME/.agents/skills" &&
test ! -e "$HOME/.agents/skills/pr-review" &&
ln -s "$(pwd)/agent-skills/skills/pr-review" "$HOME/.agents/skills/pr-review"
```

If you already have a copy, check its location before installing. Keep the whole directory together. To update a linked installation, run `git pull --ff-only` inside the clone.

## Validate the installation

```sh
skill="$HOME/.agents/skills/pr-review"
test -r "$skill/SKILL.md" &&
test -r "$skill/references/checks.md" &&
test -r "$skill/agents/openai.yaml" &&
echo "All three skill files are readable"
```

This checks file access. To verify discovery, open a new Codex session and type `$pr-review`. Try it on a PR you can read and compare the reported HEAD SHA with GitHub.

## Files and credits

- [SKILL.md](SKILL.md) defines the review workflow, severity levels, and readiness criteria.
- [references/checks.md](references/checks.md) contains mandatory technical checks for sections 2–13.
- [agents/openai.yaml](agents/openai.yaml) configures the display name and implicit invocation.

The independent reviewer, disagreement handling, and stopping rules draw inspiration from [critique-loop](https://github.com/vmt29/agent-skills/tree/main/skills/critique-loop).
