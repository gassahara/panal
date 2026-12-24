# Panal

Panal is the CURARE community-network tool: a way to share messages and resources
without depending on one kind of network, one provider, or permanent internet access.

It was designed for low-resource and restricted-connectivity scenarios: local nodes,
mesh/local wireless networks, intermittent connections, and physical media can all
carry the same resources. Online and offline work are separate phases — download and
examine resources while connected, publish and synchronise when a connection is available.

## Ideas

- **Network-agnostic sharing** — messages and resources move over whatever transport exists.
- **Local first** — a community, school, or neighbourhood node can serve its own users
  without depending on distant infrastructure.
- **Function-objects** — small composable programs automate specific cases: upload,
  download, crawling, indexing, RSS/subscription checks, and publication.
- **Functional objects** — objects communicate by passing messages in the functional
  paradigm, implemented in C: behaviour is composition of functions, not mutable
  object state. The name is deliberate, not an oxymoron.
- **Proof of execution** — a trust concept: compilation and execution themselves prove
  correctness. Trust comes from the demonstrated, reproducible execution of the
  functional objects, not from trusting a distant server or authority.
- **Personal pages** — users can maintain and publish their own pages/resources through
  nearby nodes.
- **Low-resource hardware** — the design adapts software to available equipment instead
  of requiring specialised servers.

## Repository status

This repository is a research/working archive: HTML clients, C tools, shell scripts,
experiments, and CURARE documents. It is not a packaged release. Old endpoints in the
archive are historical and should not be used.

## Fork / contact

Want to fork Panal? You're welcome to. Questions or ideas about the project: drop a
line through GitHub.

- Project: https://github.com/gassahara/panal
- https://www.stykalabria.site/
