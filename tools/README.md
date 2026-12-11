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
3. The first time, Copilot Studio asks you to create a connection. You sign in with your own account in Microsoft's sign-in window.
4. Before you add the tool, set it so the agent **asks the user before it runs**, where your version of Copilot Studio offers that setting. The agent instructions also say: show the full draft and send only after a clear "yes".
5. Add the tool and save the agent.

## Honest notes

- The Outlook connection needs a **work or school account** with a Microsoft 365 mailbox. A personal email address may not work.
- **Do not test by sending real emails to real people.** Ask the agent to draft the email, read the draft, and say "no" or "don't send". If you want to see one sent, send it only to your own address.
- Give an agent only the tools it needs. Start with one, test it, and add more later.
- Labels and menus in Copilot Studio change from time to time. If a name on your screen is slightly different, look for the closest match.

Microsoft's guide to tools: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent
