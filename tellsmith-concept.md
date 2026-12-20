# TellSmith: from meeting to approved requirements

TellSmith listens to a live client meeting and turns it into written requirements. Each requirement quotes the client's exact words. The engineer confirms them with the client on the call, and TellSmith builds an automation only from what was confirmed.

## The problem

Other tools capture what was said, but someone still has to turn that into a written plan by hand, usually after the call has ended and the context has faded. So the build often misses what the client meant, and the team has to redo the work. TellSmith turns the call itself into approved requirements, then builds the automation from them — nothing gets built from a requirement the client never actually agreed to.

## How it works

1. Listen — TellSmith listens to the call and writes down every sentence as it's said.
2. Propose — it drafts requirements from what the client actually says, each one linked back to the line that said it. Anything it can't verify against the transcript can't be approved.
3. Approve — the engineer reviews each requirement and approves, flags it as needs work, or drops it before anything gets built.
4. Build — once approved, TellSmith builds the automation and tests it against five sample cases.

## Example

The example below uses a few terms — they're defined in Key terms, below.

A client says, "Send new leads to the right salesperson, and reject anything we can't support." TellSmith turns that into a requirement the engineer approves, then builds an n8n workflow and runs it against five test cases using a mock CRM: a valid lead, a lead missing an email, a lead from an unsupported region, a failed CRM call, and an unexpected response. All five produced the correct result, confirmed against a real, locally running n8n instance — no live customer system was used. Today, the engineer records that the client agreed; the client doesn't confirm it directly yet.

## Key terms

- **n8n** — a tool that connects apps and runs tasks automatically.
- **CRM** — software a company uses to track its customers.
- **Transcript** — a written copy of everything said in a meeting.
- **Requirement** — something the client needs the automation to do.

## What TellSmith does not do yet

TellSmith is a working prototype. It hasn't been tested on a full real client call yet. All tests used a mock CRM and made-up leads, not a real customer's system.
