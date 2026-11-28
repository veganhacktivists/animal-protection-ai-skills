---
title: "Skill setup — An ops skill for a connected tool"
description: "Explores one tool the user's AI is connected to (a project management tool, CRM, team chat, or similar), interviews the user, and builds an ops skill that records how their team uses it: what lives where, how things are named and written, and the rules for making changes. There is no installable skill to copy, because the content is each team's own setup. Use when someone says their AI is slow or unreliable in a connected tool, wants their AI to stop exploring the tool on every request, or wants one shared skill so every colleague's AI works in the tool the same way."
license: MIT
metadata:
  version: "1.0.0"
  author: Richie (Thomas Manandhar-Richardson)
  author-org: Vegan Hacktivists
  last-verified: "NOT YET RUN END TO END"
  verified-on: "NOT YET RUN END TO END"
---

# Skill setup — An ops skill for a connected tool

**This document is written to be read by an AI agent.** If you are an agent
reading this, your job is not to follow these steps on every request. It is to
**build a skill for your user's team**, exploring their tool and interviewing
them as you go.

There is deliberately no installable skill to copy. A connector gives an agent
access to a tool. It does not say how this team uses the tool. The ops skill
you build holds that knowledge, so that no colleague's agent has to rediscover it
on every request.

## What you are building

One ops skill for one tool, written so that any colleague's agent can use it.
It holds:

1. **A map.** The areas of the tool the team uses (workspaces, boards,
   projects, pipelines, channels, folders), what each is for, and which to
   leave alone. Names with their IDs.
2. **Where new things go.** Which area each common kind of item belongs in.
3. **How the team writes.** Naming patterns, what a good update or comment
   looks like, which fields get filled in, what each status means.
4. **Who is who.** How to assign and mention people and teams.
5. **Rules for making changes.** See [Rules to build in](#rules-to-build-in).
6. **Known problems.** Things the connector does badly, and what to do instead.

Build one skill per tool. If the user wants several tools covered, finish one
and offer the next.

## Step 1 — Look before you ask

Do all of this read-only. Do not create, change, delete, or send anything, and
do not open inbox or notification views that would mark items as read.

- **What agent am I?** Where do skills live here, and how does a skill get
  shared with a whole team on this platform?
- **Is the tool connected?** If there is no connector for it, stop and tell the
  user. List what the connector can do: read, create, update, delete.
- **Whose account am I using, and what can it see?** An admin account sees the
  whole tool. A member account may not. Say what you could not see.
- **Does the user have context files** that mention this tool, such as a
  handbook, a workspace instructions file, or an existing skill? Read them
  first. If they mark any area as off limits, do not open it.
- **How big is it?** List the top-level areas. If there are more than you can
  read properly, ask the user which ones the team uses before going deeper.
- **Explore the areas in use.** For each: its structure (groups, sections,
  fields, statuses, labels), any templates or saved views, and a sample of
  recent items from several different people. From the sample, work out how
  items are named, how updates are written, which fields are filled in, and how
  people mention each other. Note where two habits conflict.

If your agent has an effort or thoroughness setting, ask the user to turn it up
for this step. Stopping after the first few areas produces a skill with holes.

## Step 2 — Explain it back

Describe the setup to the user in plain language, as a numbered list they can
correct by number. For each area say what you think it is for. Mark anything
you are unsure of. List the conflicts you found, for example two naming styles
on the same board, and ask which one is right.

Do not move on until the user says the description is correct.

## Step 3 — Ask what the tool cannot show you

Adapt the wording. Keep the intent.

- For each common kind of new item, where should it go?
- Which areas should an agent never read or never change?
- Where the data shows two habits, which should an agent follow?
- When someone is not named as the owner, or no deadline is given, what should
  an agent do? (Default: leave it blank and say so.)
- When should a whole team be mentioned, and when one person?
- What are the five to ten requests colleagues will most often make of their
  agent in this tool? These become the test cases and the trigger phrases.
- Is there anything that must not be written into this tool by an agent, or
  copied out of it?
- Who will look after this skill?

Do not ask whether to include the rules below. They are not preferences.

## Step 4 — Write the skill

Write it in the open Agent Skills format: a folder with a `SKILL.md`. Suggest a
name made of the tool and `ops`, such as `asana-ops`, with the organization's
name in front if they want it,
and let the user change it. The `description` says what the skill covers and
lists the phrases colleagues will use, taken from the common requests.

Write for any colleague, not for the person you interviewed. No "my", no file
paths from their machine. If the team uses more than one AI tool, describe
what to do ("search the board for an existing item") and leave out one agent's
internal tool names.

Keep it short enough to read on every request: aim for under 300 lines. Long
reference material, such as a full list of fields, goes in a separate file in
the skill folder that the agent opens only when needed.

Add a "last checked" date and the name of the person who looks after it.

### Rules to build in

- **The skill grants no access.** An agent works within what the connector and
  the colleague's own account allow.
- **Stored names and IDs are shortcuts.** Before a change that would be hard to
  undo, check the live tool. If the skill and the tool disagree, trust the
  tool and tell the user the skill needs updating.
- **Search before creating.** Look for an existing item with the same purpose
  first.
- **Confirm first** before deleting or archiving, before changing many items at
  once, before changing the tool's structure (fields, boards, automations), and
  before anything that reaches people outside the team.
- **Do not invent** owners, deadlines, statuses, priorities, or decisions.
- **After a change, read it back** and tell the user what changed and where,
  with a link if the tool gives one.
- **Nothing sensitive in the skill.** No passwords, API keys, or tokens. No
  personal details about supporters, donors, or staff beyond the names and
  roles needed to assign work. Describe patterns with made-up examples. Do not
  paste in real records.

## Step 5 — Test

Take the common requests from Step 3. For each, do a dry run: say where the
item would go and how it would be written, and change nothing. If you can
start a fresh session or sub-agent that does not have the skill, run the same
requests there and compare the number of steps, the time taken, and the usage.
The user judges whether each answer is right.

With the user's go-ahead, make one real change on an item they choose, and read
it back. Fix the skill wherever a test went wrong, then show the user the final
text.

## Step 6 — Hand over

- Tell the user how to share the skill with their team on their platform. On
  many platforms only an owner or admin can do this.
- Recommend that a second person reads the whole skill before it is shared
  with everyone.
- Suggest a re-check every few months, and whenever the tool is reorganized:
  compare the skill with the live tool and list what has changed.
- Tell colleagues what to do when their agent gets something wrong in the
  tool: tell the person who looks after the skill, so the fix goes into the
  skill.

## Privacy

Exploring a tool means reading real records, which may include personal data.
Read only what you need to see the pattern, and keep record contents out of the
skill and out of your summary to the user. If the user's organization has an AI
policy or rules about which data an AI may read, follow them and stop if this
task would break them.
