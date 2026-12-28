# Race strategy worker warm-up planner

> **Status:** Project concept and engineering specification, 28 December 2026. Implementation is pending.

A short first-practice compute burst can miss its decision deadline if workers start cold.

## Proposed workflow

**Input**

Historical startup durations by worker class, session UTC times, warm capacity, allowed prewarm interval and expected demand.

**Output**

Candidate prewarm start times with readiness probability, warm idle minutes and unmet demand.

## First acceptance scenario

Compare a burst at 14:00 with a 95th-percentile cold start of 90 s against a 60 s prewarm. Mark insufficient lead time and calculate the earliest candidate meeting the configured target.

## Design boundaries

The rehearsal uses recorded startup measurements and estimates only. It will not allocate cloud resources or make cost commitments.

This is an independent, AI-assisted portfolio design for a motorsport-related workflow. The proposed scenario is synthetic and is a target for future tests.
