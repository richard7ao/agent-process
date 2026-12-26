# The process my AI agents run

Garry Kasparov, on the two amateurs who won a chess tournament with grandmasters in it: "Weak human + machine + better process was superior to a strong computer alone and, more remarkably, superior to a strong human + machine + inferior process." ([The New York Review of Books, 2010](https://www.nybooks.com/articles/2010/02/11/the-chess-master-and-the-computer/))

This is my process. I set the order on 22 December 2026, because work was coming back marked done when it didn't do what I'd asked.

## Paste this into your agents' instructions

In Claude Code that's the file `CLAUDE.md`. In Codex it's `AGENTS.md`.

```text
When I ask for something, take it
through these steps, in this order.

1. Answer me first: what you
   understood, what you'll do, and
   when I'll have it.
2. Write it down with a number and
   an owner.
3. Show me three ideas that are
   different from each other, and
   say which one you'd pick. Carry
   on with that one while I look.
   Wait for my answer if it sets how
   a new product looks, costs money,
   goes public or can't be undone.
4. Make it where it will be used,
   not as a demo beside it.
5. Test it yourself from start to
   finish, with one thing going
   wrong and one retry.
6. Give it to an agent that didn't
   make it, to try to break it. Fix
   what it finds.
7. Send me one message: what I asked
   for in my own words, what you
   did, what nobody has tested, the
   one thing to open, and who
   checked it.

If it fails step 6 three times, or
stops moving, send me that message
anyway and say what's stuck.

A plain question needs none of this.
Your answer is the only message. But
if acting on it could cost money,
lose something or go public, have
another agent check it first.
```

## The two things it needs

**Somewhere to write requests down.** The request ledger is the file I use for step 2, and the rules that go with it. If you use it, one agent gives out the numbers, and the rest write "no number" until it does.

**A second agent for step 6.** If you only have one, open a new chat. Give it the work and what you asked for, and none of the conversation that made it. That's a second look, but it's still the same model, so it can miss the same things. Check anything that matters yourself.
