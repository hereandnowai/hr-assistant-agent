# Build Caramel AI in eleven steps

The same steps as the video, in plain words. Copilot Studio changes its screens from time to time: if a label on your screen is slightly different, look for the closest match.

## Part 1. Get the files

**Step 1. Get the repo.** Open https://github.com/hereandnowai/hr-assistant-agent, select the green **Code** button, then **Download ZIP**. Find the ZIP in your Downloads folder and unzip it. You now have a folder called `hr-assistant-agent-main` with these folders inside: `instructions`, `knowledge`, `skills`, `tools` and `docs`. Keep this folder open: you will come back to it three times.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Your password and any sign-in code go only into Microsoft's own sign-in page, never into a chat.

**Step 3. New agent.** On the home page, start a new agent.

**Step 4. Name it.** Call it `Caramel AI`.

## Part 3. Give it a job description and a handbook

**Step 5. Instructions.** Open `hr-assistant-agent-main/instructions/agent-instructions.md`, copy all of the text, and paste it into the **Instructions** box. These are the agent's job description and house rules.

**Step 6. Clear the defaults.** A new agent comes with a default tool and a default knowledge source (in our build: the **Work IQ** tool and the **Search all websites** knowledge). Remove both, so that Caramel AI answers only from our HR documents and starts with no tools. The **Tools** section is now empty.

**Step 7. Knowledge.** Select the plus next to **Knowledge**, choose to upload files, go to `hr-assistant-agent-main/knowledge/`, select the four files (`01_leave_policy.docx`, `02_work_from_home_policy.docx`, `03_expense_and_travel_policy.pdf`, `04_benefits_faq.docx`), and select **Add to agent**. Wait until every file shows that it is ready.

## Part 4. Teach it skills, then test it

**Step 8. Skills.** Select the plus next to **Skills**, choose **Upload a skill**, go to `hr-assistant-agent-main/skills/hr-answer-from-policy/` and pick `SKILL.md`. Repeat for the other three folders, one `SKILL.md` at a time: `hr-leave-request-helper`, `hr-new-joiner-week-one`, `hr-write-job-description`.

**Step 9. Save.** Save the agent with the save (disk) icon.

**Step 10. Test.** Open **Preview** and paste the five prompts from [test-prompts.md](test-prompts.md). Answers can take a little while. Check that each answer names its source, that it refuses to approve leave, and that it says so when the documents don't cover something.

## Part 5. Connect one tool

**Step 11. Tools.** Select the plus next to **Tools**, search for **Office 365 Outlook**, choose **Send an email (V2)**, create the connection with your own account, set the tool to ask the user before it runs where that setting is offered, add it and save. Test it with a draft only, never by emailing real people. Details: [tools/README.md](../tools/README.md).

## Done

A trial lets you build and test the agent, but not publish it. The agent can still make mistakes, so a person from HR checks anything important.
