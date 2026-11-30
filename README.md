# T3 Sidebar Sections

A sidebar mod for [T3 Code](https://t3.codes). Running threads go to the top, finished chats you haven't opened get a **Done** section, and everything you've already seen folds into a collapsible **Idle** section above Settled.

It is plain theme CSS. Nothing in the app is patched.

![Sidebar with Working at the top and Snoozed, Idle and Settled at the bottom](screenshot.png)

## Install

Paste this into any T3 Code chat:

```
Install the T3 sidebar mod from https://github.com/yorkeccak/t3-sidebar-sections (follow AGENTS.md)
```

Or by hand: open T3's theme editor and paste [`sidebar.css`](sidebar.css) into **Custom CSS**.

## What you get

| Section | What's in it |
|---|---|
| **Working** | Running threads, at the top |
| **Done** | Threads with an unread result or waiting on you (Done, Input, Approval, Failed, Request, Woke). Open one and it drops to Idle |
| **Idle** | Threads you've already seen. Click the header to expand or collapse |
| **Snoozed / Settled** | Unchanged, at the bottom |

## Notes

- Needs **Settings → Working section** on (the default). It does nothing with the Labs "boring sidebar".
- Idle starts collapsed after a reload.
- It targets T3's internal markup, so a T3 update can break it. If that happens, the sidebar just falls back to the normal order.
- To undo, switch your theme back to **T3 Code**.

Tested on T3 Code nightly 0.1.14 (2026-11-30).
