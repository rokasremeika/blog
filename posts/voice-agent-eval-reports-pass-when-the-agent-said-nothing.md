> Originally published at https://www.dreamchasers.lt/blog/voice-agent-eval-reports-pass-when-the-agent-said-nothing
> by Rokas Remeika, Realtime Voice & Telephony Field Notes.

By Rokas Remeika. Published 4 December 2026.

Home-grown scorers usually reduce to checking whether a transcript contains an expected phrase, defaulting everything else to a boolean pass or fail. In voice, both defaults are wrong. An empty transcript trivially satisfies any negative constraint check, scoring a dead session as a clean pass. Conversely, an observational scenario asserts nothing and defaults to a failure. The fix requires two strict rules: absence of an expectation is never a failure, and silence is never a pass. This requires typed verdicts rather than booleans.

## Symptoms

Left to the obvious defaults, a test run where the voice agent said nothing comes back green. The agent might say nothing at all, or die immediately after the greeting. Despite this, the evaluation report marks the scenario as a pass because the agent did not say any forbidden words.

At the same time, scenarios that never declared an expectation are counted as failures. You might add a scenario recorded for observation only, with nothing to assert. The test runner marks these observation runs as failed, which drags the overall denominator down. The top-line pass rate stops meaning anything. Neither a green pass rate nor a red pass rate reflects whether the agent actually succeeded.

## What is actually happening

Home-grown scorers usually reduce to a simple logic check: did the final transcript contain the expected phrase, or did it avoid a forbidden phrase. Everything else defaults to a boolean pass or fail.

Both of these defaults are wrong in a voice context. An empty or near-empty transcript trivially satisfies any "must not say X" check. If the test asserts that the agent must not reveal its system prompt, and the agent crashes before speaking a single word, the forbidden text is absent. A scorer returning a boolean evaluates this absence as a clean run.

Conversely, a scenario recorded for observation only has nothing to assert. When the scorer processes the transcript, the list of expectations is empty. The scoring function iterates over the non-existent expectations, finds zero confirmed matches, and defaults to a failure. The scorer has no way to say that nothing was claimed in this run. It forces every interaction into a binary outcome, which flatters the system under test during crashes and penalizes it during observation.

## How to confirm it

1. Query your evaluation logs for passed runs that enforce a negative constraint, and sort them by transcript length ascending. Expect to find zero-length or single-turn transcripts marked as a pass, confirming the scorer is rewarding silence.
2. Create a new test scenario with an empty list of assertions and execute a single run. Expect the test harness to report a failure, confirming the scorer lacks an explicit state for observation runs.
3. Inspect the return type of your transcript evaluation function. Expect a boolean type. Finding a strict boolean confirms the vocabulary of the harness is too narrow to express a run that concluded without assertions.

## How it works

These two bugs are extremely common in first-draft evaluation code. I built the fix into the harness as design rules from the start rather than repairing them after a bad metric. The fix requires two strict rules: absence of an expectation is never a failure, and silence is never a pass.

To enforce this, verdicts in the harness are typed rather than boolean. There are exactly five kinds of verdicts: pass, fail, recorded, latency, and never-reached-a-terminal-state.

The `recorded` verdict means the run completed and there was nothing to assert. The `latency` verdict is reserved for timing-only runs. By expanding the vocabulary, the scorer can accurately describe what happened without contaminating the pass rate.

Scenarios themselves are declarative data rather than code. They consist of a name, a run shape, the expected terminal state, a maximum turn count, and a structured persona. The run shape must be defined as oracle, record-only, or latency-only.

The persona is built from typed dimensions, plus a free-form extension bag for whatever dimension the current sweep varies. Adding a scenario or an experiment arm is a data edit, not a code change. This data-driven approach is what makes a sweep matrix possible at all. You can vary the extension bag across whatever dimension the current sweep tests without touching the evaluation logic.

The harness records three core execution fields on every run. The verdict kind is recorded per run alongside the scenario name and the run shape. The terminal state reached, or the explicit absence of one, is also logged.

This approach generalizes to any agent evaluation across voice or text. The transferable part is that a scorer must be able to say a run asserted nothing without failing it, and it must refuse to award a pass to a transcript with no agent output.

## What I would check first

1. Audit the code block that evaluates negative constraints. Expect a direct boolean check. This confirms the scorer cannot distinguish between an absent target word and an absent agent, which is the exact flaw hiding your dead sessions.
2. Isolate the longest-running scenarios in your test suite and check their failure rates. Expect scenarios with complex conversations to fail on a timeout exception. This rules out an assertion failure and indicates you need an explicit turn cap metric to differentiate logical failure from turn exhaustion.
3. Inspect failing runs for scenarios that omitted test assertions. Expect these observational runs to be counted as failures despite having nothing to assert. This confirms the failure is caused by an unasserted scenario dragging down the pass rate rather than a flawed conversation.

## Distinguishing timeouts from failures

A voice agent can fail by producing the wrong answer, but it can also fail by refusing to yield the turn or by looping endlessly. A simple timeout aborts the run but often throws a generic network or harness exception, masking the actual model behavior.

The scenario schema defines exactly one maximum turn cap per scenario. The harness tracks the turn count actively. When a run hits this cap, it is halted and assigned the verdict never-reached-a-terminal-state while recording the turn count against the cap. This makes cap-exhausted runs distinguishable from logical failures where the agent provided an incorrect answer. You can see immediately whether a degraded pass rate is due to bad reasoning or a loop that never reached a terminal state.

If you run into issues where the caller talks over the agent before the turn completes, diagnosing the audio stream is the next step. I wrote about that specific timing failure in [voice agent test harness false interruption: why the synthetic caller talks over](/blog/voice-agent-test-harness-false-interruption-why-the-synthetic-caller-talks-over/).

## Managing the evaluation matrix

Because scenarios are data, you generate the execution matrix dynamically. You do not maintain a separate Python file for every combination of persona and prompt constraint.

When you run these large sweeps, you will find that deterministic string matching is brittle in exactly the way spontaneous speech is. The agent might omit a word you expected, causing a failure on a perfectly good answer. You solve this by scoring in two tiers, matching deterministic stems and substrings before evaluating transcripts with a model. I covered this architecture in [the scorer is a program too, and it is wrong more often than the agent](/blog/the-scorer-is-a-program-too-and-it-is-wrong-more-often-than-the-agent/).

Once the results land, you have to decide whether the agent actually improved. Doing this by inspecting the output table contaminates your decision with knowledge of the data. The correct method is to pre-register a table of contract clauses that resolve each sweep to met, partial, or revert against predetermined bands. I detailed this process in [write the acceptance table before you know the numbers](/blog/write-the-acceptance-table-before-you-know-the-numbers/).

## Common questions

**Why do my voice agent eval scenarios pass when the agent crashes?**

Your scorer likely defaults to a boolean pass when evaluating negative constraints. An empty transcript contains no forbidden words, so it trivially satisfies the rule.

**Why do observational eval runs count as failures?**

When a scenario declares no expectations, a basic scorer loop finds zero passing assertions and falls back to a default failure. The harness lacks a dedicated verdict for recorded-only runs.

**How do I parameterize a voice agent test sweep?**

Structure your scenarios as declarative data rather than executable code. Define a persona schema with an extension field for sweep variables, so adding an experiment arm is a data edit.

**How should a test harness handle a conversation that never ends?**

Define a maximum turn cap per scenario. When the conversation hits the cap, assign the verdict never-reached-a-terminal-state while logging the turn count against the scenario cap. This distinguishes looping logic from failed assertions.

Canonical URL: https://www.dreamchasers.lt/blog/voice-agent-eval-reports-pass-when-the-agent-said-nothing
