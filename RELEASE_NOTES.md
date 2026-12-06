# kitview release notes

kitview is a live view of the AI agents working on my agent-kit projects: who's running, what they're doing, the messages they send each other, and a big red button to pause them all.

## 1.0.1 (2 Dec 2026)

- kitview has its own icon now. The mark in the top-left corner doubles as the browser tab icon and the desktop/Start menu shortcut icon, with light and dark versions. A small thing, but it was bugging me.

## 1.0.0 (1 Dec 2026)

The release where the agents get a way to talk to each other: a shared **message bus**.

**The bus**
- Agents can post messages, read their mail, claim a file so two of them don't edit it at once, and report progress. Every message is checked so an agent can't pretend to be someone else, and some messages are held until the right agent approves them.
- There are guard rails built in: message size limits, a cap on posts per hour, and a pause (with an alert) when two agents go back and forth without actually changing anything.
- Claims left behind by agents that have finished are cleaned up automatically.

**On the page**
- The message log shows bus messages next to the agents' own transcripts, including who a held message is waiting on and why a refused one was refused.
- Each builder's card shows its progress (for example "2/5" plus a note).
- Labels stay readable when you zoom out, and builders with nothing to show are grouped into one node instead of cluttering the graph.

**Pause all**
- **Pause all** stops every agent in every watched project. While paused they can still read files, but they can't change anything. **Resume** lifts it. The paused state survives a reload, and if kitview can't tell whether a pause is on, it assumes it is (better safe than sorry).

**Setting it up in a project**
- One installer command switches the bus on in a project: it registers the server and hooks, and adds the safety rules. `--remove` undoes exactly what it added and nothing more.

**Under the hood**
- The bus stays fast with thousands of messages. It only re-reads what changed, and a run with 6,000 messages is part of the performance tests.
- Lots of fixes from two rounds of independent review, each with a test that fails if the fix is removed.
- A check against my real agent data (counts only, never content) runs before each release to catch anything the test fixtures miss.
