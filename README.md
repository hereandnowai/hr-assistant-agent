# Caramel AI: an HR assistant agent in Microsoft Copilot Studio

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

**Build an HR assistant that answers from your own policies, names its source, and knows when to say "ask HR".** No code needed. This repository holds everything you upload to Microsoft Copilot Studio to build **Caramel AI, the HR assistant of HERE AND NOW AI**: the instructions, four sample HR documents, four skills, and a guide to connecting one tool.

> Sample material for a classroom demo. The HR documents are not the real policies of any company, and all numbers in them are invented for the demo. This project is not a product of, or endorsed by, Microsoft.

## The four building blocks

Think of the agent as a brand-new HR assistant on their first day.

| Building block | The everyday picture | In this repository |
|---|---|---|
| **Instructions** | Their job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The company handbook on their desk | [knowledge/](knowledge/): four sample HR documents |
| **Skills** | Routines they were trained on, like handling a leave request | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems, like the company email | [tools/README.md](tools/README.md): one Outlook action |

## Folder map

```text
hr-assistant-agent/
├── README.md                      you are here
├── LICENSE                        MIT
├── instructions/
│   └── agent-instructions.md      paste into the Instructions box
├── knowledge/
│   ├── 01_leave_policy.docx
│   ├── 02_work_from_home_policy.docx
│   ├── 03_expense_and_travel_policy.pdf
│   ├── 04_benefits_faq.docx
│   └── README.md
├── skills/
│   ├── hr-answer-from-policy/SKILL.md
│   ├── hr-leave-request-helper/SKILL.md
│   ├── hr-new-joiner-week-one/SKILL.md
│   ├── hr-write-job-description/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                  the one tool we add, and how
└── docs/
    ├── build-steps.md             the eleven steps in plain words
    └── test-prompts.md            five prompts to test your agent
```

## Get the files

1. On this page, select the green **Code** button, then **Download ZIP**.
2. Open your **Downloads** folder and unzip the file. You get a folder called **`hr-assistant-agent-main`**.
3. Keep that folder handy: you upload files from `knowledge/` and `skills/` inside it, and copy the text from `instructions/`.

No GitHub account is needed to download the ZIP.

## Build it in about ten minutes

1. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account.
2. Create a new agent and name it `Caramel AI HR Assistant`.
3. Paste [instructions/agent-instructions.md](instructions/agent-instructions.md) into **Instructions**.
4. Remove the default tool and the default knowledge source the new agent comes with, so it answers only from your documents.
5. Save once, then add the four files from `knowledge/` and wait until the upload message finishes and the four files appear under Knowledge.
6. Upload the four skills, one `SKILL.md` at a time.
7. Save, then test with the prompts in [docs/test-prompts.md](docs/test-prompts.md).
8. Optional: connect one tool, as described in [tools/README.md](tools/README.md).

Every step, with the exact folders and files: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **A trial can build and test, but not publish.** To share the agent with colleagues, your organization needs the right Copilot Studio license. Check Microsoft's current terms.
- **Answers can be wrong.** The agent is told to answer only from the documents and to name its source, but AI can still make mistakes. A person from HR checks anything important.
- **The agent never decides.** It does not approve leave or expenses; a manager or the HR team does.
- **Don't put sensitive data in the chat**: no health details, bank or ID numbers, or passwords.
- **Use your own policies for real work**, reviewed by your HR team. These sample documents are for learning only.
- Copilot Studio's screens change from time to time. If a label looks different, look for the closest match.

## Adapt it for your team

Replace the four documents in `knowledge/` with your own policies, keep the section numbers, and change the company name in the instructions. Then run the five test prompts again.

## License

MIT, see [LICENSE](LICENSE). Microsoft, Copilot Studio, Office 365 and Outlook are trademarks of the Microsoft group of companies.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. To collaborate, or to build an AI integration, an AI project or an AI product, contact us: [info@hereandnowai.com](mailto:info@hereandnowai.com) · +91 996 296 1000

[Website](https://hereandnowai.com) · [Blog](https://hereandnowai.com/blog) · [YouTube](https://youtube.com/@hereandnow_ai) · [LinkedIn](https://www.linkedin.com/company/hereandnowai/) · [Instagram](https://instagram.com/hereandnow_ai) · [X](https://x.com/hereandnowai) · [Facebook](https://www.facebook.com/hereandnowai) · [GitHub](https://github.com/hereandnowai) · [WhatsApp channel](https://whatsapp.com/channel/0029VbDZAwfJ3juzZVehEB1x)
