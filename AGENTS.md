# AGENTS.md

How to write in this repository: for AI agents, and for the people who
work with them or without them.

## What this is

The design of pnut-os, an operating system for small phones on Apache
NuttX. Decisions come before code: each part is proposed here as an RFC,
reviewed, accepted, and only then built in
[pnut-labs/pnut-os](https://github.com/pnut-labs/pnut-os). The docs site,
<https://pnut-labs.github.io/docs/>, says how each part was built.

- `rfcs/`: the RFCs, their process and their index (`rfcs/README.md`).
- `current/`: pnut-os v2, the system the RFCs started from.
- `hardware/`: the devices pnut-os runs on.

## Writing an RFC

1. Copy `rfcs/0000-template.md` to `rfcs/NNNN-short-name.md`, with the
   next free number; check the open pull requests too.
2. Fill in the header: Status *Draft*, Author, Created, Last changed
   (dates as `YYYY-MM-DD`), Supersedes / superseded by.
3. Keep the template's sections, in order: Summary, Problem, Proposal,
   Rules it follows, Alternatives, Costs and risks, Open questions.
   - **Alternatives:** what else was considered, and why not.
   - **Costs and risks:** memory, flash, power, complexity; what could go
     wrong; what has to be measured.
   - **Open questions:** each choice not made yet, with its options. An
     agent lists choices here; it does not make them.
4. Add the RFC's row to the index in `rfcs/README.md`, with the status
   *Draft*.
5. Open a pull request titled `RFC NNNN: <title>`; fill in the pull
   request template. Ideas not yet a proposal go to
   [Discussions](https://github.com/pnut-labs/design/discussions).

Other RFCs are named by number and linked (`[RFC 0007](0007-services.md)`).
Diagrams are Mermaid.

## Status

`rfcs/README.md` defines five: Draft, Accepted, Rejected, Superseded and
Implemented. Today every merged RFC is *Accepted*; a draft is *Draft*,
in its pull request.

**An RFC is a proposal until the maintainer accepts it.** An agent drafts
it in a pull request with the status *Draft*. It never sets the status to
*Accepted*, or to any other status, and never merges a pull request.

## Changing an accepted RFC

- `rfcs/README.md`: an accepted RFC is not rewritten to change its
  decision. A new RFC supersedes it, and both say so at the top. Small
  corrections (a typo, clearer wording) need no new RFC.
- In practice, accepted RFCs are also amended in place, often to match
  what was built: a pull request of its own, titled
  `RFC NNNN: <what changes>` (for example
  `RFC 0037: resume tokens, late answers, shell ids, tasks' exits`), or
  naming several RFCs (`RFC 0023, 0024, 0006, 0007, 0030: ...`). It says
  what changes and why. Set each RFC's *Last changed* to the day of the
  change. An amendment is a proposal too, until the maintainer accepts
  it.

## Writing style

Plain words, short sentences. Say what a thing does before how. Numbers
with their units. Every document says its status and the date it last
changed at the top.

The repository is public. Examples use made-up data only: no real phone
number, name, message, Wi-Fi network, position, key or private URL.

## Licence

The documents are under [CC-BY-4.0](LICENSE). What you contribute is
published under it too.
