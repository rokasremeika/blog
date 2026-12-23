> Originally published at https://www.dreamchasers.lt/blog/reproducing-a-ten-minute-realtime-session-recycle-in-five-seconds
> by Rokas Remeika, Realtime Voice & Telephony Field Notes.

By Rokas Remeika. Published 2 December 2026.

Realtime voice agent failures like ten-minute session recycles and missing turn-terminal events are expensive because they run on the provider's schedule. You cannot ask a provider to recycle a session on command. The fix is to inject faults at your own boundary. Build an environment-gated timer that triggers your real reconnect path after a few seconds, and a counter that swallows the Nth turn-terminal event. By driving the real integration paths locally and keeping the injectors disabled in production, you turn a ten-minute wait into a five-second test loop.

## Symptoms

- A realtime websocket reconnect only fails at the ten-minute mark during live provider session recycles.
- The voice agent stalls after an interruption when the provider drops the turn-terminal event.
- Every attempt to test a fix requires initiating a test call and sitting in silence with a stopwatch for ten minutes to see if the session drops.
- The misleading observation is believing the bug lies in the network layer. The failure resembles an unexpected transport crash, but it is initiated on the provider's side by a schedule or a dropped event.

## What is actually happening

The worst failures in a voice agent occur on the provider's schedule rather than yours. When a provider decides to recycle long realtime sessions, they send a server-initiated session-recycle notice. You cannot force them to send this notice early. You cannot hit an API endpoint that instructs the provider to recycle the active session immediately.

The same mechanical restriction applies to missing turn-terminal events. When a caller barges in, the provider stops model generation. Occasionally, a server-side race condition means the provider drops the terminal event for that interrupted generation. You cannot ask the provider to deliberately drop an event just to see how your client reacts.

Because these triggering events are strictly provider-side, the client code written to handle them is rarely exercised. It is written once, usually based on a guess about what the event sequence will look like, and then it is never run again until it fails on a live caller.

The fundamental problem is the feedback loop, not the logic. Nobody iterates efficiently on a ten-minute edit-test cycle. Iterating against a live provider forces a ten-minute wait on every test run, making debugging impractical. Because the cycle is unbearable, fixes become guesses shipped hopefully, and the handlers remain the most fragile code in the repository.

## How to confirm it

1. Measure the iteration time of your current reconnect fix. Time the gap between saving a code change, establishing a call, and seeing the logic execute. Expect this to take ten minutes because the recycle notice is scheduled provider-side. A loop this slow confirms you lack a local reproduction mechanism.
2. Search your codebase for the session-recycle handling function and cross-reference this with your test suite logs. Expect to see zero test invocations of the integration path if it requires a live provider to trigger the execution.
3. Examine your production logs for a stalled session where the caller barged in. Trace the lifecycle of the active generation by event timestamps. Expect to see the user speech event logged, followed by a sudden stop in audio packets, but no subsequent terminal event for the generation. This confirms the provider swallowed the event, rather than your client crashing.

## How it works

The fix is fault injection at your own boundary, sitting directly inside your handling of session events, rather than attempting to mock the provider. Two injectors cover the two failures that matter most:

The first injector is an environment-gated timer. When enabled locally, it sets a timeout upon session start. After five seconds, it raises the exact same internal reconnect path that a real provider-initiated session recycle raises after ten minutes. This allows me to verify that the handler correctly restores the transport and resumes the context, without waiting for the actual limit.

The second injector is an environment-gated counter. It monitors the incoming parsed event stream. When the agent reaches the Nth turn, the injector deliberately swallows the turn-terminal event. This forces the state machine into the same stalled condition that happens when a real caller interrupts at the wrong moment.

Both of these injectors default to off. They are completely inert in production. Most importantly, they drive the real session event handling path directly rather than routing through a test double.

To make this architecture safe and maintainable, I pull the watchdog logic out of the event handlers. The "should I act now" logic for a stalled turn is extracted into pure decision functions. These functions take explicit timestamps and explicit boolean states as arguments. This means the boundary cases are unit-testable entirely without an active session. The pure functions handle the logic, and the local injectors handle the integration behavior that a pure function cannot cover.

Instrumentation is critical here. The system emits the exact same event stream in injected runs as it does in real ones. A local reproduction must be directly comparable to the incident it aims to reproduce. The application also asserts that the injectors are off in production explicitly during boot, rather than relying on a default flag slipping through.

## What I would check first

1. Start a session with your timer injector set to fire after five seconds to observe the reconnect handler under controlled timing. If the connection drops at exactly ten minutes in production, this rules out turn-state bugs and confirms a scheduled recycle limit. If the session stays alive indefinitely, this rules out connection limits and confirms the bug is tied to conversational states.
2. Log parsed session events at your application boundary to verify whether the terminal event reached your client. If the terminal event is absent from the logs when a failure occurs, this rules out your handler and confirms the provider dropped it. If the event exists in the logs but the failure still happens, this rules out the provider and confirms your state machine is swallowing the event.
3. Trigger a manual reconnect while the voice agent is actively streaming a response. If the session reconnects but the agent stays silent, the turn died with the transport and requires a reconnect re-drive watchdog (/blog/voice-agent-goes-silent-after-a-websocket-reconnect/).

## The cost of mocking the provider

Engineers often try to solve unreproducible failures by building a mock server that mimics the realtime provider. This is consistently a mistake. Mocking a realtime provider requires replicating their exact event sequence, their frame timing, and their undocumented edge cases.

A fake server passes your tests locally while the application fails in production. By injecting the fault directly at your own internal boundary, where the parsed event first enters your domain logic, you skip the need to build a fake provider. You focus entirely on how your system responds to the signal.

## Expanding to other scheduled limits

This pattern generalizes far beyond ten-minute reconnects. It applies to any provider-scheduled failure on any stack. Rate limits, authentication token expiry, automatic connection recycling, and partial event delivery all follow the same mechanical shape.

You find the point in your own code where the provider's event enters your system, and you put an environment-gated flag precisely there. The implementation cost is typically a few lines of conditional logic. The return on that small investment is turning an unreproducible production incident into a deterministic test you can run in a loop every five seconds.

## Common questions

**How do I test a websocket reconnect that only happens at ten minutes?**

Do not mock the provider. Instead, build an environment-gated timer in your session handler that forces your real reconnect path to execute after five seconds.

**Why does my voice agent ignore user barge-ins randomly?**

The provider can drop the turn-terminal event when a caller interrupts at the exact wrong moment. Test your local recovery logic by injecting a counter that swallows the Nth terminal event.

**Should I unit test websocket session reconnections?**

Unit test the pure decision logic by extracting state and timestamps into a pure function. Use local fault injection for testing the actual integration behavior and state recovery.

Canonical URL: https://www.dreamchasers.lt/blog/reproducing-a-ten-minute-realtime-session-recycle-in-five-seconds
