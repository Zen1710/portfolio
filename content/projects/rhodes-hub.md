---
title: Rhodes Hub
summary: A local web app with image and music tools, from compressing photos to splitting a song into vocals and instrumental with an AI model. Files never leave the machine.
date: 2026-11
stack: [sveltekit, typescript, tailwindcss, nodejs, python, ffmpeg]
repo: https://github.com/Zen1710/rhodes-hub
cover: /projects/rhodes-hub.png
---

## What it is

A hub of file tools that runs on my own Mac instead of on upload-and-wait websites. A SvelteKit server on `127.0.0.1` does the work with native tools (`sharp` for images, `ffmpeg` for audio, and a Python AI model for vocal separation), so files stay on the machine and there are no size limits set by someone else's server.

## Features

- Image tools: compress, resize, convert format (including HEIC and AVIF), and sharpen
- Music tools: convert audio format and bitrate, and remove vocals to get separate Vocals and Instrumental tracks
- Drop, paste, or pick a whole folder; every file becomes a Job with its own progress, cancel, retry, and download
- Compare a result with the original using a slider, and play each separated track before downloading it
- Search every tool from a command palette with `⌘K`
- A tool whose dependency is missing shows as Not ready with the exact command that fixes it, while the others keep working
- Everything the UI does is also available as a small HTTP API, documented in the README

## How it is built

SvelteKit with Svelte 5 and Tailwind CSS v4 on `adapter-node`. Each tool is one folder with a client-safe `meta.ts` (formats, limits, settings) and a server-only `run.ts`; the sidebar, routes, validation, and API are generated from that registry. Jobs run in two Lanes: heavy AI work one at a time, light tools two at a time, with uploads streamed to disk and results cleaned up after 24 hours.

Remove vocal runs the MDX-Net model through `python-audio-separator`, in a Python environment managed by `uv`. The first test on an 8 GB M1 took almost 18 minutes for a 3.5-minute song and filled the swap; tuning the segment size brought it down to under a minute at 2.4 GB of memory with nearly the same output. The core (Lanes, Job states, cancel and retry, validation, cleanup) was written test-first with Vitest, and the AI tool is tested against a fake Python script so the suite runs in seconds.
