# Build Your Own Everything — Pro

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Level](https://img.shields.io/badge/level-beginner--to--advanced-blue) ![License](https://img.shields.io/badge/license-MIT-green)

> Master programming by rebuilding your favorite technologies from scratch — with AI-era projects included.

Premium AI agent skills: https://www.agensi.io/creators/ahmad-hasnain

Tutorials teach you syntax. Rebuilding real tools teaches you systems. This guide turns famous categories of software into small, finishable projects you write yourself, so every abstraction you later use is one you have already met from the inside.

## Table of Contents

- [How to Use This Guide](#how-to-use-this-guide)
- [The Build Loop](#the-build-loop)
- [Project Map](#project-map)
- [AI Agent](#1-ai-agent)
- [Database](#2-database)
- [Git](#3-git)
- [Container Runtime](#4-container-runtime)
- [Web Server](#5-web-server)
- [Blockchain](#6-blockchain)
- [Search Engine](#7-search-engine)
- [Video Editor](#8-video-editor)
- [Chat App](#9-chat-app)
- [Operating System Basics](#10-operating-system-basics)
- [Choosing Your Path](#choosing-your-path)
- [Quality Checklist](#quality-checklist)
- [Contributing](#contributing)
- [License](#license)

## How to Use This Guide

1. Pick one project that matches your current level.
2. Read only the concepts list before you start.
3. Build the smallest version that works end to end.
4. Add one feature at a time and test it immediately.
5. Write a short README for your version explaining your design.
6. Compare your design with the real tool only after finishing.
7. Repeat with a harder project in the same or a new category.

### Rules That Make This Work

- [ ] No copying source code from the original project
- [ ] Use only the standard library for version one where possible
- [ ] Keep a build journal of decisions and dead ends
- [ ] Ship something small before adding stretch goals
- [ ] Name your files by responsibility, not by tutorial step

## The Build Loop

| Stage | Question to Answer | Output |
|---|---|---|
| Scope | What is the smallest useful version? | One-sentence spec |
| Model | What data moves through the system? | Diagram or table |
| Core | What is the one hard mechanism? | Working prototype |
| Edges | What breaks with bad input? | Tests and error handling |
| Polish | Can a stranger run it? | README and examples |
| Reflect | What would you redesign? | Journal entry |

## Project Map

| # | Project | Difficulty | Weekend? | Core Idea |
|---|---|---|---|---|
| 1 | AI agent | Medium | Yes | Tool-using loop |
| 2 | Database | Hard | No | Storage plus queries |
| 3 | Git | Medium | Yes | Content-addressed history |
| 4 | Container runtime | Hard | No | Isolation primitives |
| 5 | Web server | Easy | Yes | Sockets plus HTTP |
| 6 | Blockchain | Medium | Yes | Hash-linked records |
| 7 | Search engine | Medium | Yes | Inverted index |
| 8 | Video editor | Hard | No | Timeline plus rendering |
| 9 | Chat app | Easy | Yes | Real-time messaging |
| 10 | OS basics | Hard | No | Scheduling and memory |

## 1. AI Agent

**Difficulty:** Medium · **You will learn:** prompts, tools, memory, guardrails

Core concepts: a model call, a tool registry, a loop that decides the next action, short-term conversation memory, and a stop condition.

Build steps:

- [ ] Send one prompt and print the reply
- [ ] Define two tools with clear input schemas
- [ ] Parse the model's tool request and run the tool
- [ ] Feed tool results back into the conversation
- [ ] Add a maximum-step limit and error recovery
- [ ] Log every step so runs are debuggable

Stretch goals: persistent memory, multi-agent handoffs, human approval before risky actions, evaluation set of test tasks.

## 2. Database

**Difficulty:** Hard · **You will learn:** files, indexing, parsing, transactions

Core concepts: append-only storage, key lookup, an index, a tiny query language, and crash safety.

Build steps:

- [ ] Store key-value pairs in a file
- [ ] Reload data on startup
- [ ] Add an in-memory index for fast reads
- [ ] Support insert, get, update, and delete
- [ ] Add simple filtering queries
- [ ] Handle corrupted or partial last writes

Stretch goals: B-tree pages, write-ahead log, concurrent readers, a SQL-like parser.

## 3. Git

**Difficulty:** Medium · **You will learn:** hashing, graphs, snapshots

Core concepts: content hashing, objects, trees, commits as a graph, and references pointing at commits.

Build steps:

- [ ] Initialize a repository folder
- [ ] Hash file contents and store blobs
- [ ] Snapshot a directory as a tree
- [ ] Create commits with parent pointers
- [ ] Show history by walking the graph
- [ ] Restore an older snapshot

Stretch goals: branches, merging, diff output, remotes over a simple protocol.

## 4. Container Runtime

**Difficulty:** Hard · **You will learn:** processes, namespaces, resource limits

Core concepts: process isolation, filesystem views, resource quotas, and image layers. Work only on machines you own and understand the safety implications first.

Build steps:

- [ ] Run a command as a child process
- [ ] Give it a restricted working directory
- [ ] Limit CPU and memory where your OS allows
- [ ] Capture logs separately from your own output
- [ ] Add start, stop, and list commands
- [ ] Clean up reliably when processes exit

Stretch goals: layered images, networking between containers, a tiny orchestrator.

## 5. Web Server

**Difficulty:** Easy · **You will learn:** sockets, HTTP, routing

Core concepts: listening sockets, request parsing, status codes, headers, and static file serving.

Build steps:

- [ ] Accept a TCP connection
- [ ] Parse the request line and headers
- [ ] Route paths to handler functions
- [ ] Serve an HTML file with correct headers
- [ ] Return a proper 404 page
- [ ] Handle several requests without crashing

Stretch goals: keep-alive connections, JSON APIs, middleware, TLS termination notes.

## 6. Blockchain

**Difficulty:** Medium · **You will learn:** hashing, signatures, consensus basics

Core concepts: blocks linked by hashes, transactions, digital signatures, and a rule for agreeing on history.

Build steps:

- [ ] Define a block with data and previous hash
- [ ] Chain blocks and verify the chain
- [ ] Add signed transactions with key pairs
- [ ] Reject tampered blocks in tests
- [ ] Simulate two nodes exchanging blocks
- [ ] Resolve conflicting histories with a simple rule

Stretch goals: proof-of-work difficulty, a wallet CLI, smart-contract-like scripts.

## 7. Search Engine

**Difficulty:** Medium · **You will learn:** tokenizing, indexing, ranking

Core concepts: documents, tokens, an inverted index, term frequency, and relevance ranking.

Build steps:

- [ ] Load a folder of text documents
- [ ] Tokenize and normalize words
- [ ] Build an inverted index
- [ ] Answer single-word and multi-word queries
- [ ] Rank results with a simple scoring formula
- [ ] Show highlighted snippets

Stretch goals: stemming, phrase search, incremental indexing, a web UI.

## 8. Video Editor

**Difficulty:** Hard · **You will learn:** media pipelines, timelines, rendering

Core concepts: clips on a timeline, trimming, transitions, audio mixing, and exporting frames.

Build steps:

- [ ] Load clips and read their durations
- [ ] Place clips on a timeline model
- [ ] Trim start and end points
- [ ] Render a preview of one segment
- [ ] Add text overlays
- [ ] Export a finished file

Stretch goals: transitions, keyframed effects, waveform display, undo history.

## 9. Chat App

**Difficulty:** Easy · **You will learn:** real-time transport, presence, state

Core concepts: persistent connections, rooms, message ordering, and reconnect handling.

Build steps:

- [ ] Broadcast a message to connected clients
- [ ] Add usernames and join/leave notices
- [ ] Create separate rooms
- [ ] Persist recent history
- [ ] Handle disconnects and reconnects
- [ ] Add typing indicators

Stretch goals: end-to-end encryption concepts, file sharing, moderation tools, mobile layout.

## 10. Operating System Basics

**Difficulty:** Hard · **You will learn:** boot process, scheduling, memory

Core concepts: booting, interrupts, processes, scheduling, and virtual memory. Start in an emulator, never on hardware you depend on.

Build steps:

- [ ] Boot a tiny kernel in an emulator
- [ ] Print text to the screen
- [ ] Handle keyboard input
- [ ] Implement a simple round-robin scheduler
- [ ] Allocate and free memory blocks
- [ ] Run two tasks that take turns

Stretch goals: a shell, a filesystem, user-mode programs, system calls.

## Choosing Your Path

| If you love… | Start with | Then try |
|---|---|---|
| AI products | AI agent | Search engine |
| Backend systems | Web server | Database |
| Developer tools | Git | Container runtime |
| Creative tools | Chat app | Video editor |
| Low-level code | OS basics | Container runtime |
| Crypto concepts | Blockchain | Database |

### A 12-Week Sprint

| Weeks | Focus | Deliverable |
|---|---|---|
| 1–2 | Web server | Server with routing and tests |
| 3–4 | Chat app | Rooms and history |
| 5–6 | Git | Commits, history, restore |
| 7–8 | AI agent | Tools, memory, guardrails |
| 9–10 | Search engine | Index and ranking |
| 11–12 | Database | Storage, queries, recovery |

## Quality Checklist

- [ ] A stranger can run it from the README alone
- [ ] The core mechanism is explained in your own words
- [ ] Edge cases fail gracefully, not silently
- [ ] Tests cover the happiest path and one failure path
- [ ] You can name three things the real tool does better
- [ ] Your journal records at least one design you abandoned

## Contributing

Contributions are welcome. Suggest a new category, a clearer build step, or a stretch goal by opening an issue first. Keep every addition original: describe concepts in your own words and never paste code or text from the projects that inspired a category. Small, focused pull requests are reviewed fastest.

## License

Released under the MIT License. You are free to use, copy, modify, and share this guide with attribution.
