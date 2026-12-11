# Skills for Caramel AI

A skill is a routine the agent was trained on, like an HR assistant who knows exactly how to handle a leave request. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to **Skills**, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file from the folder you unzipped (for example `hr-assistant-agent-main/skills/hr-answer-from-policy/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [hr-answer-from-policy](hr-answer-from-policy/SKILL.md) | An employee asks about leave, working from home, expenses, travel or benefits. |
| [hr-leave-request-helper](hr-leave-request-helper/SKILL.md) | An employee wants to take time off or asks how to request leave. |
| [hr-new-joiner-week-one](hr-new-joiner-week-one/SKILL.md) | A new employee, or their manager, asks what to do in the first week. |
| [hr-write-job-description](hr-write-job-description/SKILL.md) | A manager asks to write or improve a job description. |

Microsoft's guide to skills: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing
