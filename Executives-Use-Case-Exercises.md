# Executives use case exercises

In these exercises, you take on the role of an executive at **Northwind Traders**. You use Microsoft 365 Copilot to cut through project noise, prepare leadership-ready summaries, analyze the numbers, plan new work, and build an agent that answers executive questions on demand.

## Lab overview

| Exercise | Focus | Estimated time |
|---|---|---|
| [Exercise 1](#exercise-1-synthesize-communication-insights-across-microsoft-teams) | Synthesize communication insights across Microsoft Teams | 30 minutes |
| [Exercise 2](#exercise-2-drive-business-outcomes-using-microsoft-365-copilot) | Drive business outcomes using Microsoft 365 Copilot | 45 minutes |

## Before you begin

- You're signed in to the lab tenant with an account that has a **Microsoft 365 Copilot** license.
- The lab tenant contains sample Northwind Traders project content (Teams channels, chats, meetings, emails, and files).
- You can open **Microsoft Teams**, **Word**, **Excel**, **Planner**, and the **Microsoft 365 Copilot** app (https://m365.cloud.microsoft).

> [!NOTE]
> Copilot responses are generated, so your output won't match the examples or other learners' output exactly. That's expected. If a response isn't useful, rephrase the prompt or add more context.

> [!TIP]
> Text in square brackets, such as `[Project name]`, is a placeholder. Replace it with the project, channel, or file name used in your lab environment.

---

## Exercise 1: Synthesize communication insights across Microsoft Teams

**Scenario:** You lead several initiatives and don't have time to read every channel post, chat, and meeting recap. You use Copilot in Teams to get the full picture fast and turn it into an executive summary.

### Task 1: Use Copilot Chat in Teams to synthesize communications for a project

1. Open **Microsoft Teams**.
1. In the left app bar, select **Copilot**.
1. Make sure the toggle at the top of Copilot Chat is set to **Work** so Copilot can use your Microsoft 365 data.
1. Enter the following prompt, then press **Enter**:

    ```text
    Summarize all communications about [Project name] from the last two weeks across Teams chats, channel posts, meetings, and emails. Group the summary into: key decisions, open issues, risks, and next steps.
    ```

1. Review the response. Hover over or select the **reference numbers** to see which chats, meetings, emails, or files Copilot used.
1. Refine the response with a follow-up prompt:

    ```text
    Which of these open issues need an executive decision, and who owns each one?
    ```

1. Follow up once more to check for gaps:

    ```text
    Are there any conflicting statements or unresolved disagreements between team members about [Project name]?
    ```

1. Keep this conversation open. You use it again in Task 4.

✅ **Checkpoint:** You have a categorized summary of project communications with cited sources.

### Task 2: Use Copilot in a Teams chat session to summarize a project discussion

1. In Teams, select **Chat** in the left app bar.
1. Open the group chat for the project, such as `[Project name] team chat`.
1. In the upper-right corner of the chat, select the **Copilot** icon. The Copilot pane opens to the right of the conversation.
1. Select a suggested prompt such as **Highlight key points**, or enter:

    ```text
    Summarize this chat from the last 7 days. What decisions were made and what action items were assigned?
    ```

1. Ask a follow-up question about the conversation:

    ```text
    What questions were asked in this chat that haven't been answered yet?
    ```

1. Ask Copilot to draft a reply you could post:

    ```text
    Draft a short message to the team that confirms the decisions and lists each action item with its owner.
    ```

1. Copy the draft, paste it in the chat compose box, and edit it as needed. **Don't send it** unless your instructor asks you to.

> [!NOTE]
> Copilot in a chat only uses the messages in that chat. To summarize across many chats, channels, and meetings, use Copilot Chat as you did in Task 1.

✅ **Checkpoint:** You have a summary of the chat, a list of unanswered questions, and a draft follow-up message.

### Task 3: Use Copilot Chat in Teams to collect cross-project insights

1. In the left app bar, select **Copilot** and start a **New chat**.
1. Confirm the toggle is set to **Work**.
1. Enter a prompt that compares projects:

    ```text
    Compare the status of [Project A], [Project B], and [Project C] using recent Teams messages, meetings, emails, and files. Show the results in a table with columns for project, overall status, top risk, upcoming milestone, and owner.
    ```

1. Look for patterns across projects:

    ```text
    What common risks, dependencies, or resource conflicts appear across these projects?
    ```

1. Narrow the focus to what matters to leadership:

    ```text
    Which project needs the most executive attention this week, and why? Cite your sources.
    ```

1. To focus Copilot on specific content, type **/** in the prompt box and select a file, meeting, or person, then ask:

    ```text
    Using /[file or meeting name], what budget or timeline concerns were raised?
    ```

✅ **Checkpoint:** You have a cross-project comparison table and a list of shared risks.

### Task 4: Use Copilot in Teams to prepare an executive summary

1. Return to the Copilot Chat conversation from Task 1 or Task 3, or start a **New chat**.
1. Enter the following prompt:

    ```text
    Using what we've discussed, write a one-page executive summary for the leadership team. Include: a 3-sentence overview, status of each project (on track, at risk, or off track), top 3 risks with mitigations, decisions needed from leadership, and next steps with owners and dates.
    ```

1. Adjust the tone and length:

    ```text
    Make it more concise and use a confident, professional tone suitable for the CEO.
    ```

1. Under the response, select **Copy** to copy the summary.
1. Optionally, select **Edit in Pages** (if available) to open the summary as a Copilot Page you can refine and share.
1. Paste the summary into a new message to yourself or a document so you can reuse it in Exercise 2.

✅ **Checkpoint:** You have a concise, leadership-ready executive summary.

---

## Exercise 2: Drive business outcomes using Microsoft 365 Copilot

**Scenario:** Building on your insights from Teams, you now prepare a formal briefing, analyze the budget forecast, kick off a new project, and create an agent that answers executive questions about Northwind Traders.

### Task 1: Use Copilot in Word to create an executive briefing report

1. Open **Word** (desktop or https://www.office.com) and create a **Blank document**.
1. In the **Draft with Copilot** box at the top of the page (or select the **Copilot** icon in the margin), enter:

    ```text
    Create an executive briefing report for the Northwind Traders leadership team about [Project name]. Include an executive summary, current status, key metrics, risks and mitigations, decisions required, and recommended next steps.
    ```

1. To ground the draft in your own content, select **Reference your content** (or type **/**) and choose one or two lab files, such as `[Project status report].docx`.
1. Select **Generate**.
1. Review the draft, then select **Keep it**. To change it first, enter a refinement in the box, for example:

    ```text
    Make the risks section a table with columns for risk, impact, likelihood, and mitigation.
    ```

1. Select **Copilot** on the **Home** ribbon to open the Copilot pane, then ask:

    ```text
    Summarize this document in 5 bullet points for a busy executive.
    ```

1. Copy the bullet points and paste them at the top of the document under a heading named **Key takeaways**.
1. Save the document as `Executive Briefing - [Project name].docx` in **OneDrive**.

✅ **Checkpoint:** You have a structured executive briefing report saved to OneDrive.

### Task 2: Use Copilot in Excel to perform budget forecast analysis

1. Open the lab workbook `[Northwind budget forecast].xlsx` from **OneDrive** or **SharePoint**.

    > [!IMPORTANT]
    > Copilot in Excel requires the file to be saved in OneDrive or SharePoint with **AutoSave** on. The data must be formatted as an Excel table. If it isn't, select any cell in the data, then select **Home** > **Format as Table**.

1. On the **Home** ribbon, select **Copilot**.
1. Get an overview of the data:

    ```text
    Summarize this budget data. What are the total budgeted and actual amounts by department?
    ```

1. Identify variances:

    ```text
    Add a column that calculates the variance between budget and actual for each row, and highlight rows where spending is more than 10% over budget.
    ```

1. Review the proposed formula column, then select **Insert column**.
1. Ask for a forecast insight:

    ```text
    Based on current spending trends, which departments are likely to exceed their annual budget? Show the results in a chart.
    ```

1. Select **Add to a new sheet** to add the chart and analysis to the workbook.
1. Ask Copilot for an executive takeaway:

    ```text
    Give me three key insights from this budget analysis that I should share with the leadership team.
    ```

1. Copy the insights and add them to your Word briefing report from Task 1.

✅ **Checkpoint:** Your workbook has a variance column, a chart on a new sheet, and three key insights.

### Task 3: Use the AI Project Manager agent in Planner to create a new project plan

1. Open **Planner** in Teams (select **Apps** > **Planner**) or go to https://planner.cloud.microsoft.
1. Select **+ New plan**.
1. Enter a plan name, such as `Northwind [New initiative name]`, choose a **Premium plan** (required for Project Manager), and select **Create**.
1. In the plan, open the **Goals** view and select **Add goal**. Add two or three goals, for example:
    - `Launch the new customer portal by end of Q2`
    - `Reduce order processing time by 20%`
1. Open the **Project Manager** agent (select the **Project Manager** icon or **Get started** in the plan).
1. Enter a prompt to generate the plan:

    ```text
    Create a project plan to achieve these goals. Break the work into phases with tasks, suggested durations, and dependencies.
    ```

1. Review the tasks the agent suggests. Edit, remove, or add tasks as needed, then add them to the plan.
1. Assign at least three tasks to team members and set due dates.
1. Switch to the **Timeline** (or **Grid**) view to review the schedule.
1. Ask the agent for a status report:

    ```text
    Create a status report for this plan that I can share with stakeholders.
    ```

> [!NOTE]
> The Project Manager agent in Planner is evolving, so button names and menu locations may differ slightly from these steps. Look for the **Project Manager** or **Copilot** entry point in your plan.

✅ **Checkpoint:** You have a new plan with goals, AI-generated tasks, assignments, and a status report.

### Task 4: Create a Northwind Business Insights agent

1. Go to the **Microsoft 365 Copilot** app at https://m365.cloud.microsoft, or open **Copilot** in Teams.
1. In the left pane, under **Agents**, select **Create agent** (or **New agent**).
1. Select the **Configure** tab and enter the following:

    | Field | Value |
    |---|---|
    | **Name** | `Northwind Business Insights` |
    | **Description** | `Answers executive questions about Northwind Traders projects, budgets, and business performance.` |

1. In **Instructions**, enter:

    ```text
    You are a business insights assistant for Northwind Traders executives.
    - Answer questions using only the knowledge sources provided.
    - Lead with the answer, then give supporting details in short bullet points.
    - Use tables when comparing projects, departments, or numbers.
    - Always cite the source document.
    - If the information isn't in the knowledge sources, say so. Don't guess.
    - Keep a professional, concise tone suitable for senior leaders.
    ```

1. Under **Knowledge**, add the Northwind content:
    - Select the SharePoint site or folder that contains the Northwind lab files, **or**
    - Upload or select specific files, such as your executive briefing report (Task 1) and budget workbook (Task 2).
1. Under **Starter prompts**, add two or three prompts, for example:

    | Title | Message |
    |---|---|
    | Project status | `What is the current status of all active Northwind projects?` |
    | Budget risks | `Which departments are over budget and by how much?` |
    | Decisions needed | `What decisions are waiting on the leadership team?` |

1. Use the **Test** pane on the right to try a question and confirm the agent responds as expected.
1. Select **Create**. When prompted, choose who to share the agent with (**Only you** is fine for this lab), then select **Go to agent**.

✅ **Checkpoint:** The Northwind Business Insights agent appears under **Agents** in Copilot.

### Task 5: Use the Northwind Business Insights agent to answer executive questions

1. In the Copilot left pane, under **Agents**, select **Northwind Business Insights**.
1. Select one of the starter prompts and review the response and its citations.
1. Ask the following executive questions, one at a time:

    ```text
    What are the top three risks across Northwind's current projects?
    ```

    ```text
    Compare budget versus actual spending by department in a table.
    ```

    ```text
    Based on the briefing report and budget data, what should leadership prioritize next quarter?
    ```

1. Test the agent's guardrails with a question it can't answer from its knowledge:

    ```text
    What is Northwind's stock price today?
    ```

    The agent should say it doesn't have that information instead of guessing.
1. If a response isn't what you expected, return to the agent and select **Edit**. Update the **Instructions** or **Knowledge**, select **Update**, and test again.

✅ **Checkpoint:** The agent answers executive questions with cited sources and declines questions outside its knowledge.

---

## Summary

In these exercises, you:

- Synthesized project communications across Teams chats, channels, meetings, and email.
- Summarized a single project discussion and drafted a follow-up message.
- Compared multiple projects and produced a leadership-ready executive summary.
- Created an executive briefing report in Word and a budget forecast analysis in Excel.
- Built a new project plan with the Project Manager agent in Planner.
- Created and used a Northwind Business Insights agent to answer executive questions.

**Congratulations!** You've completed the Executives use case exercises.
