# Implementation for: Anti-Detection — Request Fingerprint Randomization

## Issue
https://github.com/runveil-io/core/issues/45

## Solution
## Context
From design doc `12-anti-detection.md`: Provider API calls should not be easily fingerprinted by upstream AI companies. Multiple Providers making identical-pattern calls from different IPs would reveal a relay network.

## Task
Add fingerprint randomization to `src/provider/index.ts`:

1. Randomize `anthropic-version` header within compatible range
2. Add slight random delay (0-500ms jitter) before API calls
3. Randomize `max_tokens` ±5% (round to nearest 100)
4. Rotate User-Agent str
