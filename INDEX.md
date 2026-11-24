# Skills index

Every skill in this repo, generated from each skill's `SKILL.md` frontmatter by `tools/build_index.py`. Do not edit by hand.

If you are an AI agent reading this on a user's behalf: each entry below says what the skill does, who wrote it, what it needs, and when it was last confirmed working. Read the linked `SKILL.md`, and the skill's `README.md` if it has one, before recommending or installing a skill. The README holds the install and setup steps. To download and install a skill yourself, follow https://raw.githubusercontent.com/veganhacktivists/animal-protection-ai-skills/main/FOR-AI-AGENTS.md. Check the requirements against what the user has available. The user can ask you to install a modified copy; skills are plain text and adapting them is expected.

Machine-readable version: [`index.json`](index.json). Install instructions: [README](README.md#installing-a-skill).

12 skills and 1 automation.

## [ai-readiness-self-assessment](skills/ai-readiness-self-assessment/SKILL.md)

Scores an organization's AI adoption against seven fixed competencies (model access and plan tier, memory and custom instructions, projects and knowledge grounding, agent skills, automations, meeting capture, and coding agent use), each rated 0 to 3 with evidence, plus a one-line verdict naming the binding constraint. Use when someone asks "how mature is our AI use", "assess our AI readiness", "score us on AI adoption", "audit our AI setup", "where are we weak on AI", or wants a structured baseline before planning training or a rollout. Needs real evidence about the organization, not general AI knowledge, so gather that first rather than guessing.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-09-08 on Claude Code, Claude Cowork
- **Requirements:** None. Works with the agent alone. It needs real evidence about the organization, gathered one of two ways:

## [ai-smell](skills/ai-smell/SKILL.md)

Removes AI smells (AI writing tells) from text with minimal changes, keeping the original wording and structure intact. Not a rewrite tool. Use when someone pastes AI-generated or AI-assisted text and says "fix this", "check this for AI smells", "make this sound human", "de-AI this", "strip the AI tells", or "this reads like ChatGPT wrote it". Do NOT trigger for general editing or proofreading requests that don't mention AI voice.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 2.2.0
- **Last verified:** 2026-10-08 on Claude Code, Claude Cowork
- **Requirements:** None. Works with the agent alone.

## [assess-relevance](skills/assess-relevance/SKILL.md)

Reads a report, blog post, paper, policy brief, announcement, web page, or file and gives a clear verdict on whether it is relevant to the user's day-to-day work in animal advocacy — Highly relevant, Possibly relevant, or Not relevant — with a plain-language explanation of why. Use this whenever the user shares a URL or file and asks anything like "is this relevant to me?", "should I read this?", "is this worth my time?", "does this matter for my work?", "triage this report", "assess relevance", or "/assess-relevance" — even if they just paste a link and say "worth reading?". Also use it when the user shares several links or files and wants to know which ones to prioritise.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-09-08 on Claude Code, Claude Cowork
- **Requirements:** None. Works with the agent alone. Gives a sharper answer when the agent has some saved context about the user's work (a memory feature, a project's custom instructions, or a `CLAUDE.md`/`AGENTS.md` file) — without that, it falls back to a best-effort verdict for a typical animal protection worker and says so.

## [catch-up](skills/catch-up/SKILL.md)

Catch the user up on a long-running conversation they have not looked at in days or months. Produces exactly three short sections: what they originally asked for, a high-level summary of where things got to, and what the next decision is for them (with a short list of recommended options), in no more than twelve sentences total. Use whenever the user says 'catch me up', '/catch-up', 'catch up', 'where were we', 'where did we get to', 'what were we doing here', 'remind me what this is', 'what's the state of this', 'recap this', 'summarise this thread/conversation', or reopens an old session and asks what it was about. Also use when they name another conversation to be caught up on ('catch me up on the grant application one'). Do NOT use for catching up on messages, email, or the day ahead.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-09-07 on Claude Code, Claude Cowork
- **Requirements:** None. Works with the agent alone. Catching up on a *different* conversation needs an agent that can search its own past sessions (Claude Code and Codex can; a fresh browser chat usually cannot). Without that, the user pastes the conversation in.

## [decision-frameworks](skills/decision-frameworks/SKILL.md)

Takes one real decision a leader faces and runs it through nine decision-making frameworks: a pre-mortem, a "what am I missing?" check, scale, neglectedness and tractability (the effective altruism test), the counterfactual (what would happen anyway), prioritisation, the Pareto (80/20) principle, a bias check from Kahneman's Thinking, Fast and Slow, forecasting the odds as in Tetlock's Superforecasting, and the Heath brothers' WRAP method. Then gives a one-screen summary of where the frameworks agree, where they conflict, what would change the answer and the next cheap test. The leader can run all nine or pick a few. Use when someone says "stress-test this decision", "help me decide between X and Y", "should we do X?", "run the decision frameworks on this", "pre-mortem this plan", "what am I missing?", "poke holes in my strategy", "what's the counterfactual?", "apply WRAP to this", or "what are the odds this works?". Not for scoping a research project, or for building a persona of an expert or stakeholder.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-11-24 on Claude Code
- **Requirements:** None. Works with the agent alone.

## [graph-advisor](skills/graph-advisor/SKILL.md)

Critiques data visualisations and suggests improvements to communicate their goal clearly and engagingly. Use this skill whenever the user shares a chart, graph, or visualisation and asks for feedback, a review, editing notes, or critique, even if they just paste an image and say "what do you think?", "how is this?", or "any improvements?". Also trigger for requests like "critique this graph", "review this chart", "is this viz any good", "graph feedback", "make this chart better", or "/graph-advisor". If the user uploads a chart image with minimal framing, default to using this skill rather than just describing the graph. Do NOT rewrite or regenerate the graph unless the user explicitly asks; give structured bullet-point critique only.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-09-07 on Claude Code, Claude Cowork
- **Requirements:** None. Works with the agent alone. The agent needs to be able to see the chart, so paste the image or the chart file into the conversation. If the agent cannot view images, describe the chart in words or share the data and the plotting code.

## [meeting-wisdom-bank](skills/meeting-wisdom-bank/SKILL.md)

After a meeting where I gave advice, reads the full transcript and pulls out what is worth keeping from what I said: my advice and the reasoning behind it, ideas I raised, and short real stories I told that show a principle. Other people's points stay out. Each item is rewritten so a colleague, or a colleague's AI agent, can use it without having been on the call. Then saves the result to my wisdom bank as a Markdown file, Word document, Google Doc or Notion page. Use whenever someone says "add this meeting to my wisdom bank", "extract the wisdom from this call", "save the advice I gave in that meeting", "capture my feedback from today's one-to-ones", "what did I say in that call that my team should keep", or points at a transcript and wants the good advice kept for their team. Not for meeting summaries, minutes or action items.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.2.1
- **Last verified:** 2026-11-08 on Claude Code
- **Requirements:** - **A meeting transcript.** The full transcript, from a meeting recorder (for example Fathom, Otter or Fireflies, or the transcripts Zoom, Google Meet and Microsoft Teams make), from a file, or pasted into the chat. If the agent has a connector to the user's recorder, it fetches the transcript itself. - **Somewhere to save the bank,** in one of these formats: - Markdown files: an agent that can write files on the user's computer, such as Claude Code, Claude Cowork, Codex, Gemini CLI or GitHub Copilot. - Word documents: an agent that can create Word files. Coding agents need Pandoc or Python installed. - Google Docs: a Google Drive connector that can create files. - Notion pages: a Notion connector. - **Setup.** "Your user's setup" below has to be filled in before the first run. The steps are in `README.md` in this folder.

## [nonprofit-ai-work-explorer](skills/nonprofit-ai-work-explorer/SKILL.md)

Interview one nonprofit staff member, volunteer, manager, or leader about AI in their own work, their team, or their organization. Explore a range of opportunities or work through a specific task. End with a grounded shortlist, a small experiment, or a reason to wait, without assuming the participant speaks for everyone or has authority to implement a change.

- **Author:** Mike Wigmore (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-11-03 on Codex (simulated interviews)
- **Requirements:** None. Works with the agent alone. The agent needs access to this file and the accompanying references.

## [research-grilling](skills/research-grilling/SKILL.md)

Interviews the person running a research project, round by round, until every decision about purpose, scope, data, evidence and methods is settled, then writes a research brief plus a list of questions to send the client. Use whenever someone is starting, scoping or kicking off a research project, has just won or been sent a proposal, RFP or project brief, or says "grill me on this project", "research grill", "kick off this project", "what do we need to ask the client", "iron out the methods" or "pin down the methodology", even if they never say "grill". Also use when the client's answers come back and the brief needs updating. For plans that are not research projects, a general grilling skill fits better.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.1
- **Last verified:** 2026-11-08 on Claude Code
- **Requirements:** None. Works with the agent alone.

## [share-automation](skills/share-automation/SKILL.md)

Packages one of the user's automations (a scheduled task, routine or recurring prompt in Claude Cowork, Claude Code, OpenAI Codex, ChatGPT or another AI tool, or one they paste in) into a single setup prompt that someone else pastes into their own AI. That AI checks what it can do, asks which tool they use for each job (which CRM, task manager, email, notes app and so on), suggests another connector or a workaround where it can't reach one, and sets up their own version on a schedule after a trial run that changes nothing. Use whenever someone says "share this automation", "package up my X automation", "make a setup prompt for X", "send my X automation to a colleague / friend / partner organisation", "turn this scheduled task into something someone else can use", "how would someone else set up my X", or names one of their automations and wants another person or organisation to have it. Not for writing a blog post about an automation, and not for building a new automation for the user themselves.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-11-15 on Claude Code
- **Requirements:** None. Works with the agent alone: the user can paste the automation in. It works best in an agent that can also list the user's scheduled tasks or automations and their past runs, read files on the computer, save a file, and hand work to a helper agent (a subagent).

## [uk-legal-sources](skills/uk-legal-sources/SKILL.md)

Find and quote UK legal, legislative and policy sources by the route that actually works. Use whenever a task involves UK law, Acts, statutory instruments, Hansard, parliamentary debates, written questions, bills, select committees, Commons Library briefings, court judgments, case law, tribunals, sentencing, the devolved parliaments, EU law, FOI requests, or government guidance and consultations, or names a source like legislation.gov.uk, Hansard, Find Case Law, BAILII, TheyWorkForYou, GOV.UK, EUR-Lex or a council licensing register. Also use when someone asks "what does the law say", "is this section in force", "has a minister said", "who did the minister meet about X", "is there a case on", "can AI search X", or wants the full text or PDF of an Act. Routes each question to open data feeds first, page fetches second, and a real browser only where a site blocks scripts, with tested scripts for legislation.gov.uk, Hansard, written questions, ministers' meetings and Find Case Law.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-11-10 on Claude Code
- **Requirements:** - Python 3 (standard library only) that you can run, with internet access to the data feeds listed in `README.md`. - Where your network settings block those feeds and the user can't change them: a real web browser you can drive on the user's computer. - With neither, you can still route the question and tell the user which address to open. `PROMPT.md` works in any AI tool.
- **Compatibility:** Needs Python 3 with internet access to UK government and Parliament data feeds, or a real web browser the agent can drive.

## [vh-ai-resources](skills/vh-ai-resources/SKILL.md)

Finds resources in the Vegan Hacktivists (VH) AI Resource Library that help with what I'm working on: how-tos, prompts, case studies, guides, trainings, tool overviews and FAQs about using AI in animal protection work. Searches the free public library at resources.veganhacktivists.org, opens the best matches, and says in a sentence or two how each one helps. Use when someone says "find VH resources on X", "does Vegan Hacktivists have anything on...", "is there a VH guide or prompt for...", "what does the VH library say about...", "find me AI resources for my grant report", or asks how an animal protection group can use AI for a task where a VH resource might help. Not for general web research, or for finding resources from other organisations.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-11-08 on Claude Code
- **Requirements:** - **Web access.** The agent must be able to open a web page, or at least search the web. Most agents can. If yours has a web search or web access setting, it needs to be on. - **Nothing else.** No account, key or connector.

## Automations

These are not skills, so they are not installed. Each is a folder with a `README.md` that explains what the automation does and who it suits, and a `setup-prompt.md` that a person pastes into their AI, or that their agent reads and follows. The prompt checks what the user's tools can do, asks about their setup, does a trial run, then schedules the automation. Point your agent at one with: "Read `<path>/README.md` and set this up for me."

### [Weekly work coach](automations/weekly-work-coach)

Once a week, your AI reads everything you asked it that week, works out what your week was really about, and challenges you with five questions: what is the bigger question behind your work, how could you be more ambitious, are you asking the right questions, what are you assuming, and are you working towards your key goals or getting bogged down in side projects. You get a review you can read in about five minutes. Only works for people who do most of their work inside an AI app.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-11-14 on Claude Code
- **Setup prompt:** [`automations/weekly-work-coach/setup-prompt.md`](automations/weekly-work-coach/setup-prompt.md)

## Setup skills

These are not installable skills. Each is a single file written for an AI agent to read and act on directly: it tells the agent how to interview its user and build them a bespoke, personal version, wired to their own accounts and tools. Point your agent at one with: "Read `<path>` and set this up for me."

### [Skill setup — Missed message task triage](setup-skills/skill-setup-missed-message-triage.md)

Interviews the user and builds them a personalised, read-only agent that periodically sweeps their messaging apps for requests that never became tasks, then proposes those as draft tasks for approval. There is no installable skill to copy: it only works wired to the specific channels, chats, and task manager the user actually has. Use when someone wants to stop losing requests that arrive as chat messages rather than tasks.

- **Author:** Richie (Thomas Manandhar-Richardson) (Vegan Hacktivists)
- **Version:** 1.0.0
- **Last verified:** 2026-09-08 on Claude Code, Claude Cowork
