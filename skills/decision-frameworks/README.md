# Setting up decision-frameworks

Bring your AI one real decision, and this skill runs it through up to nine decision-making frameworks: a pre-mortem, a "what am I missing?" check, the effective altruism test of scale, neglectedness and tractability, the counterfactual (what would happen anyway), prioritisation, the 80/20 rule, a bias check, forecasting the odds and the Heath brothers' WRAP method. It finishes with a one-screen summary of where the frameworks agree, where they conflict, what would change the answer and a cheap next step to test it. You make the final call.

Most of the frameworks come from the Week 3 homework of the Amplify for Animals course on AI for Strategic Decision Making.

## What you need first

Nothing. It works with the AI agent alone.

It works much better when your AI already knows your organisation. Before you use it:

- **Use your most capable model with thinking turned up.** For example, Claude Opus with extended thinking, ChatGPT's thinking model, or Gemini's thinking model. Strategy questions are where the stronger models pay off.
- **Give it your context.** Fill in your AI's memory with who you are and what your organisation does, or run the skill inside a project (a Gem in Gemini) that holds your strategy and plans. If you record meetings, give it the transcript of the meeting where the decision was discussed.
- **Turn on web search** if your AI has a setting for it. The forecasting framework uses it to look up how often similar things have happened before.

## Installing it

- **Claude Code and OpenAI Codex:** give your agent the link to this folder, https://github.com/veganhacktivists/animal-protection-ai-skills/tree/main/skills/decision-frameworks, and ask it to install the skill. It downloads the folder and does the rest.
- **Claude Cowork:** download the `decision-frameworks` zip from the [latest release](https://github.com/veganhacktivists/animal-protection-ai-skills/releases/latest) and upload it in Settings, under Capabilities, then Skills.
- **ChatGPT Work:** make a skill through ChatGPT's own skill-creation flow, giving it the link to this folder or the contents of `SKILL.md`. Or paste the contents of `SKILL.md` into a Project.
- **Gemini CLI:** run `gemini skills install https://github.com/veganhacktivists/animal-protection-ai-skills.git --path skills/decision-frameworks`.
- **GitHub Copilot:** run `gh skill install veganhacktivists/animal-protection-ai-skills decision-frameworks`.
- **Microsoft 365 Copilot:** upload the zip from the latest release under Customize, then Upload skill.

If your AI tool can't install skills, paste the contents of `SKILL.md` at the start of a chat. This works less well, because the AI only has the instructions in that one chat.

## Checking it works

Ask your agent: "Stress-test this decision: should we put our second campaigner on corporate outreach or on local council work for the next six months?" A made-up decision is fine for a test.

A good result starts with one message that repeats the decision back, asks a few short questions about anything missing (such as the deadline and what is at stake), and says which frameworks it plans to run. After you reply, it runs them, each in a short section with numbered points that are specific to your decision, not generic advice. It ends with a one-screen summary and leaves the decision to you. If it praises your plan or agrees with whichever option you lean towards without testing it, something is wrong.

## For AI agents installing this skill

1. Read `SKILL.md` in this folder. Tell the user in two or three sentences what the skill will do.
2. Check "What you need first" against what you can see. Ask the user before connecting an account or installing a tool.
3. Install the whole folder, not only `SKILL.md`, in your skills location. If you aren't sure how to download the folder or where your skills location is, follow https://raw.githubusercontent.com/veganhacktivists/animal-protection-ai-skills/main/FOR-AI-AGENTS.md. If the user asked for changes, install the changed copy and tell them what you changed.
4. Do not change anything outside your skills location without asking.
5. Offer to run the request under "Checking it works".
