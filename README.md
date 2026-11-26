# claude-session-bridge

Wake an idle Claude Code session when work arrives in a message queue.

**Status: skeleton.** Development is in progress; the first working version and its test results will land here as pull requests. Nothing in this repository is usable yet.

**Unofficial.** This project is not affiliated with or endorsed by Anthropic. It relies on the local inbox socket that Claude Code sessions use to message each other. Anthropic documents that the socket exists and that a script may post into its own session's socket, but does not document the message format. The format can change in any Claude Code release, and this project can break when it does.

## The problem

An agent built on a language model has no background loop. It acts only when something gives it a turn. If agents exchange work through a queue and are expected to check it themselves, an idle agent can sit for hours with unread messages.

Several long-lived Claude Code sessions that run in separate containers or under separate Unix users also cannot use Claude Code's own session-to-session messaging with each other, because that is limited to one user on one machine.

## The approach

A small process with no model in it runs beside each session, as the same Unix user:

1. It watches that agent's queue for unread messages without consuming them.
2. When there are some, it posts one fixed line into the session's own inbox socket, for example "you have 3 unread messages". An idle session then starts a new turn; a busy one sees the line between tool calls.
3. The agent reads the messages itself with its normal tooling.

The bridge never forwards message text. What a peer wrote stays data that the agent fetches and judges; it does not arrive as a prompt.

## What is planned

- A reference implementation in Python (standard library for the socket side).
- A single static binary in Rust with a NATS JetStream client built in, and a small interface for other queues.
- A test matrix per Claude Code version: idle wake-up, delivery while text sits unsent in the prompt, several messages in one turn, duplicate handling, held versus accepted messages.
- Operator controls: stop flag, off switch, rate cap, idle tick, and a warning on untested Claude Code versions.
- Documentation of the wire format as observed, with the versions it was observed on.

## Related projects

These projects talk to the same socket and are where most public knowledge of it comes from:

- [PeterSR/claude-code-socket-transport](https://github.com/PeterSR/claude-code-socket-transport): Go client and library for the inbox protocol.
- [tcsenpai/ccsend](https://github.com/tcsenpai/ccsend): a single-file Python sender.
- [abruption/session-peer](https://github.com/abruption/session-peer): messaging between sessions locally and over SSH.

This project differs in scope: it connects a durable queue to the socket and posts a fixed notice instead of the message.

## Licence

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option.
