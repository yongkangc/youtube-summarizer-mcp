---
title: The Case Against SSH
channel: Theo - t3.gg
video_url: https://www.youtube.com/watch?v=iG5mGnMM0zc
date_uploaded: 2026-12-29
date_summarized: 2026-12-29
---

## The case against remote redraws

Theo objects to using interactive remote terminals for animated coding agents, not to SSH as a secure transport. T3 Code can itself run through an SSH tunnel.

- A remote terminal receives text and control sequences. An inefficient app can repeatedly redraw large regions just to animate a spinner. SSH does not require full redraws. Theo acknowledges Claude Code improved its renderer.
- If the remote machine echoes keystrokes, typing feels delayed on high-latency links. Packet loss can stall ordered delivery. A local client can display typing immediately and sync only changed application data. WebSockets alone do not guarantee this: resending whole conversations wastes bandwidth too.
- Theo claims T3 Code used less than 1% of the bandwidth of three remote Claude Code sessions. He promotes his own product and provides no reproducible benchmark. This measures neither model costs nor coding speed.
- For mobile supervision he prefers a shared inbox, rich previews and model switching. For terminal users on unreliable networks he suggests Mosh with tmux for scrollback and session management.

[Full video](https://www.youtube.com/watch?v=iG5mGnMM0zc) · 22 minutes. Practical takeaway: sync the new message, not every animation used to display it.
