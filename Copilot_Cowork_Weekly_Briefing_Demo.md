# Demo Guide: From Inbox Chaos to a Weekly Command Center with Copilot Cowork

**Presenter:** Sarah Kong, Sr Technical Trainer
**Audience:** Learners exploring Microsoft 365 Copilot Cowork
**Demo length:** About 20–25 minutes (3 tasks plus discussion)
**Theme:** One conversation, three tasks. You start with a one-off briefing, turn it into a visual dashboard, then put it on a schedule so it runs on its own.

---

## Learning objectives

By the end of this demo, learners will be able to:

1. Write a **structured, multi-part prompt** that pulls from mail, calendar, Teams and files in one request.
2. Add **guardrails** to a prompt (privacy, sanitization, fallback text such as "Nothing new").
3. Use a **reference image** (a slide) to shape the design of a generated page.
4. Turn a one-off result into a **recurring scheduled task**.
5. Explain where Copilot's output still needs a **human review**.

---

## Demo flow at a glance

| # | Task | What Copilot produces | Key teaching point |
|---|------|-----------------------|--------------------|
| 1 | Weekly Briefing email | A formatted email sent to yourself | Structured prompts with sections, rules and an exact subject line |
| 2 | Command Center page | An HTML dashboard with eight sections, modelled on a slide | Iterating on a result and using an image as a design brief |
| 3 | Weekly auto-refresh | A scheduled task every Sunday at 5 PM ET | Moving from "do it once" to "do it for me every week" |

---

## Before class: setup checklist

- [ ] Sign in to Microsoft 365 Copilot (Cowork) with a **demo account**. Don't use your personal or production mailbox in front of learners.
- [ ] Check that the demo mailbox has a week of realistic activity: emails, a few Teams chats, meetings in the coming week and some recent files.
- [ ] Have the reference slide ready as a PNG ("Eight sections, one briefing").
- [ ] Open Outlook in a second tab so you can show the email arriving.
- [ ] Optional: have the finished `Command_Center.html` ready as a backup in case of network issues.

---

## Task 1: Generate and email a Weekly Briefing

### The prompt (copy and paste)

> Prepare my Weekly Briefing and email it to me ([your email]) so it is ready for Monday morning. Review my Microsoft 365 data from the past 7 days and the week ahead: (1) Week ahead – my meetings for Monday through Friday, flagging conflicts, back-to-back blocks, and meetings that need prep; show private appointments only as "Private appointment". (2) Inbox – important or unanswered emails from the past week that still need my action or reply. (3) Teams – key chat and channel threads where I was mentioned or decisions were made. (4) Files – documents shared with me or recently edited that are relevant to the coming week. (5) Top priorities – a short list of the 3–5 most important things to focus on this week, with deadlines. Keep it sanitized: no passwords, credentials, or sensitive personal data, and summarize rather than copy confidential content. Format the email as a clean, skimmable briefing with headings and bullets, linking to each source item. Subject: "Weekly Briefing – week of [Monday's date]". If there is nothing notable in a section, say "Nothing new" for that section.

### What to point out while it runs

- **The progress tracker:** Copilot breaks the work into steps (review meetings, then inbox, Teams and files, then write and send). Learners can see what it's doing.
- **Several sources in one request:** calendar, Outlook, Teams chats and OneDrive are all read in a single pass.
- **It reads more than subject lines:** it opened a draft reply to find out that a response was never sent.

### What the result looked like (demo data)

- **Week ahead:** 6 meetings and no conflicts. One near back-to-back block on Wednesday, one meeting flagged for prep (the Project NOVA stakeholder meeting), and none of the invites answered yet.
- **Inbox:** 6 items needing action, including an **unsent draft** to a colleague about an RRSP season presentation.
- **Teams:** a project chat with open decisions and deadlines (N1 due Tue, N2 due Wed, capacity input due Thu, go/no-go on Fri).
- **Files:** the research report and deck for upcoming training sessions.
- **Top priorities:** 5 items, each with a deadline and a link.

### Talking points

1. **Anatomy of a strong prompt.** Break the prompt down on a whiteboard:
   - **Goal:** "Prepare my Weekly Briefing and email it to me"
   - **Scope:** "past 7 days and the week ahead"
   - **Structure:** numbered sections (1)–(5)
   - **Guardrails:** "Private appointment", "sanitized", "summarize rather than copy"
   - **Format:** headings, bullets, links, exact subject line
   - **Fallback:** "Nothing new" when a section is empty
2. **Guardrails are part of the prompt, not an afterthought.** Show that private meetings were masked and that no credentials appeared, even though the mailbox had a security digest email.
3. **Timing awareness:** the request said "ready for Monday morning", but it was already Monday afternoon. Copilot noticed and built the briefing for the current week.

### Discussion question for learners

> "Which part of the prompt would you change for *your* role? What would a manager, a salesperson, or a project lead add as section 6?"

---

## Task 2: Turn it into a visual Command Center

### The prompt

> Now create a command center html of this use slide as reference of what it should be

*(Attach the "Eight sections, one briefing" slide image.)*

### The reference slide's eight sections

1. What needs your attention
2. What you need to respond to
3. Preparation for the week ahead
4. Follow-ups you may have missed
5. Suggested draft replies
6. Work completed last week
7. Risks and blockers
8. An update you could share with your manager

### What to point out

- **Short follow-up prompts work** because Copilot keeps the context. "This" referred to the briefing from Task 1, so nothing had to be re-explained.
- **The image is the design spec.** Copilot took both the **structure** (eight sections) and the **look** (coral icon badge, gray side panel, clean Segoe-style type) from the slide.
- **New sections were created from the same data:**
  - *Suggested draft replies:* ready-to-copy replies for the most urgent threads
  - *Work completed last week:* taken from what was sent, shared and created
  - *Manager update:* a short status paragraph
- **Page features to show:**
  - A sidebar with links to each section and counts (meetings, conflicts, replies needed, deadlines)
  - A Monday–Friday calendar view with color-coded flags (*Needs prep*, *Back-to-back*)
  - Draft replies that expand and collapse
  - Light and dark mode support, a layout that fits smaller screens, and clean printing

### Talking points

1. **Iterate, don't restart.** Build on the previous answer instead of writing one huge prompt from scratch.
2. **Visual references beat long descriptions.** One slide replaced a paragraph of design instructions.
3. **Human review is still required.** Copilot told us what to check:
   - The draft replies contained **assumptions** (a suggested 20-minute slot and a placeholder `[add capacity view]`).
   - "Work completed" and the manager update are an **interpretation** of sent mail and files. Check them before forwarding.
   - The page is a **snapshot** and doesn't update live (which leads into Task 3).

### Discussion question for learners

> "Which of the eight sections saves you the most time? Which one would you trust least without checking it?"

---

## Task 3: Put it on autopilot

### The prompt

> Set this command center to update every Sunday at 5pm EST

### What happened

- Copilot created a **scheduled task** named *Weekly Command Center refresh*.
- **Schedule:** every Sunday at 5:00 PM Eastern. The first run was Sunday, December 6, 2026.
- **Each run:**
  - rebuilds `Command_Center.html` for the coming Monday–Friday, keeping the same eight sections and design
  - applies the same privacy rules (private appointments masked, nothing sensitive copied)
  - **does not send emails or post messages:** draft replies stay on the page

### Talking points

1. **One-off → recurring in one sentence.** Copilot turned the conversation so far into a self-contained set of instructions that runs without you there.
2. **Safe by default.** The schedule only reads and rebuilds the page. Sending anything is left out unless you ask for it.
3. **Time zones matter.** Saying "5pm EST" fixes the schedule to Eastern time.
4. **Easy to extend.** Copilot offered to also email the briefing each Sunday. That's a good follow-up exercise for learners.

### Discussion question for learners

> "What's a weekly or daily report *you* rebuild by hand today that could be scheduled like this?"

---

## Hands-on exercise for learners (10–15 min)

1. Run a **trimmed version** of the Task 1 prompt with only sections (1) Week ahead and (5) Top priorities.
2. Add **one guardrail of your own** (for example "exclude newsletters and automated notifications").
3. Ask Copilot to **turn the result into a page** using a simple sketch or slide of your own as the reference.
4. **Bonus:** schedule it for a day and time that suits your week.

---

## Responsible AI and privacy checklist (cover before Q&A)

- [ ] Use **demo or test data** when presenting live.
- [ ] Always include a **sanitization rule**: no passwords, credentials or sensitive personal data.
- [ ] Mask **private appointments**.
- [ ] Ask Copilot to **summarize confidential content** rather than copy it.
- [ ] **Review drafts before sending.** Copilot suggests, you decide.
- [ ] Check facts that came from interpretation (status summaries, "work completed").
- [ ] Keep scheduled tasks **read-only** unless sending is clearly needed and scoped to you.

---

## Prompt cheat sheet

| Goal | Prompt pattern |
|------|----------------|
| Multi-source briefing | "Review my Microsoft 365 data from [time window]… (1)… (2)… (3)…" |
| Privacy guardrail | "Show private appointments only as 'Private appointment'. Keep it sanitized." |
| Empty-section fallback | "If there is nothing notable in a section, say 'Nothing new'." |
| Exact formatting | "Subject: '[exact text]'. Use headings and bullets, linking to each source item." |
| Visual follow-up | "Now create a [page or dashboard] of this. Use [attached image] as the reference." |
| Automation | "Set this to update every [day] at [time] [time zone]." |

---

## Wrap-up message for the class

> **Copilot Cowork doesn't just answer questions. It does the work: it gathers, organizes, designs and repeats.** Your job shifts from *assembling* the weekly picture to *reviewing and acting on* it.
