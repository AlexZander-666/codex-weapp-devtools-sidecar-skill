---
name: weapp-devtools-sidecar-debugging
description: Use when debugging WeChat Mini Program automation in this repo or similar uni-app projects, especially when a weapp-dev-mcp sidecar session connects but the page fails to render fields, page_getElements returns 0, DevTools service ports are ambiguous, or element_input cannot reach the intended control. Covers port checks, build artifact selection, render-fallback diagnosis, and sidecar verification.
---

# Weapp Devtools Sidecar Debugging

## Overview

Use the `weapp-dev-mcp` sidecar path as the primary verification chain when the goal is to prove a Mini Program page can render, expose elements, and accept automation input. Keep the debugging order strict: first make the page render fields, then confirm selectors, then prove `element_tap` and `element_input`.

## Core Rules

- Treat the DCloud automator chain and the `weapp-dev-mcp` sidecar chain as separate systems. Do not mix the DCloud `9520` flow with the sidecar `9420` flow in the same verification run.
- Prefer text- and source-based verification only. In this repo, do not rely on screenshots or visual inspection.
- When the page renders no fields, debug render/data/bootstrap first. Do not start by changing selectors.
- If automation cannot input into a wrapped component, prefer exposing a native `input` while keeping the existing form-item layout stable.

## Workflow

1. Check DevTools status first.
   Read [references/project-commands.md](./references/project-commands.md) and run the status command before touching page selectors.
2. Choose the correct build artifact.
   Prefer `dist/build/mp-weixin` for sidecar verification when `dist/dev/mp-weixin` may be stale, partially synced, or locked by DevTools.
3. Prove the page can render fields.
   If the page logs missing API configuration or request failures, make the page fall back to a blank editable form instead of a blank screen. See [references/render-failure-triage.md](./references/render-failure-triage.md).
4. Verify selectors in order.
   Confirm the card exists, then field containers, then the real editable control. Only after selectors are stable should you attempt `element_tap` or `element_input`.
5. Fix automation-hostile controls narrowly.
   If `element_input` lands on a component wrapper with no `input()` implementation, replace only that control with a native `input` and preserve surrounding layout. See [references/input-automation-patterns.md](./references/input-automation-patterns.md).
6. Re-run the sidecar proof.
   The finish line is: page renders editable fields, `page_getElements` returns the expected control, `element_input` succeeds, and a follow-up read shows the new value.

## Verification Target

Aim to prove all of the following in one chain:

- `page_getElements('.family-history-edit-card')` returns at least one card.
- `page_getElements('.family-history-edit-input')` or `page_getElements('input')` returns the editable control.
- `element_tap(...)` succeeds where needed.
- `element_input(...)` succeeds against the actual native `input`.
- A follow-up `page_getElement(...)` shows the updated value.

## Common Mistakes

- Reopening DevTools with the DCloud auto script and then assuming the sidecar websocket is still valid.
- Trusting `dist/dev/mp-weixin` when the wrapper sync step failed with `EBUSY`.
- Tweaking selectors when the page actually failed during request/bootstrap.
- Keeping `up-input` or another wrapper component even after proving the automation layer cannot input into it.
- Claiming success after logs are clean but before reading the post-input element value.
