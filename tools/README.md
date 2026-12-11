# Tools: letting the agent do things, carefully

Instructions, knowledge and skills let an agent **answer**. A tool lets it **act** in another system: send an email, create a calendar event, add a row to a list.

Think of a new HR assistant on their first day. They can read the handbook right away, but they only get access to the company email once someone sets it up, and a careful assistant still shows you an important email before sending it. Tools work the same way.

## The one tool we add

| Tool | Where to find it | What Caramel AI uses it for |
|---|---|---|
| Office 365 Outlook: **Send an email (V2)** | Tools, select the plus, then search for Outlook | Sending a leave request message to a manager, after the employee checks the draft and says "yes" |

## How to add it

1. Open the agent and go to **Tools**. A new agent built as in [the build steps](../docs/build-steps.md) shows this section empty.
2. Select the plus, search for **Office 365 Outlook**, and choose **Send an email (V2)**.
3. Select **Add**. The tool appears under **Tools**. Open it to see its details: the connection it uses (Copilot Studio uses an account connection; if it asks you to sign in, do it in Microsoft's own sign-in window), and the inputs To, Subject and Body, which the agent fills in by itself.
4. This tool dialog has no "ask before running" switch. The safety comes from the agent's instructions: show the full draft email first, and send only after the person clearly says "yes". We tested it: the agent shows the draft, and when we answer "No, don't send it", it confirms nothing was sent.
5. Save the agent.

## Honest notes

- The Outlook connection needs a **work or school account** with a Microsoft 365 mailbox. A personal email address may not work.
- **Do not test by sending real emails to real people.** Ask the agent to draft the email, read the draft, and say "no" or "don't send". If you want to see one sent, send it only to your own address.
- Give an agent only the tools it needs. Start with one, test it, and add more later.
- Labels and menus in Copilot Studio change from time to time. If a name on your screen is slightly different, look for the closest match.

Microsoft's guide to tools: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent
