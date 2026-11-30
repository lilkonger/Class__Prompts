# 💬 Northwind Traders: Teams Chat Script

### Project Horizon core team chat

**Used in:** [Executives Use Case Exercises](./Executives-Use-Case-Exercises.md), Exercise 1, Task 2

> ⚠️ **Training scenario:** Northwind Traders and all people, vendors and messages in this script are fictional. Created for Microsoft 365 Copilot hands-on exercises.

Copilot in a Teams chat can only summarize messages that are really in that chat. This script gives you a realistic project conversation to post, so Copilot has something to work with.

---

## 🧭 How to set it up

### Option A: Work in a group of three (recommended)

1. One person selects **Chat** > **New chat** in Teams and adds the other two people.
2. Name the chat **Project Horizon core team**.
3. Each person picks a role:

    | Person | Role | Character |
    |---|---|---|
    | 1 | Project Manager | **Nancy Davolio** |
    | 2 | Lead Integration Developer | **Michael Suyama** |
    | 3 | Chief Information Officer | **Laura Callahan** |

4. Post the messages below **in order**. Each person posts only their own character's lines.
5. Copy each message exactly, without the name label in front of it.

### Option B: Work with one partner

Create a chat with one other learner. One of you posts Nancy's lines, and the other posts Michael's and Laura's lines.

### Option C: Work on your own

Post the messages in a Teams channel you own, as replies to one post titled **Project Horizon core team**. Then use Copilot in that channel conversation instead of a chat.

> 💡 **Tip:** Copy each message with the copy button in the top-right corner of its code block.

---

## 📝 The messages

**1. Nancy Davolio**

```text
Morning all. Quick Horizon check-in before Monday's executive review. The ERP order API finally landed in test yesterday (Nov 19), ten days late. Contoso Digital says integration testing now slips about two weeks.
```

**2. Michael Suyama**

```text
I've had a first look at the API. Order creation works. Pricing and credit-limit checks are still returning test data only. I've logged it with the finance systems team.
```

**3. Laura Callahan**

```text
What does a two-week slip do to UAT and the February 1 go-live?
```

**4. Nancy Davolio**

```text
UAT moves from January 4 to January 11 at the earliest. That leaves three weeks of UAT before Feb 1, which is tight. Contoso has added two more developers to recover time, so contractor spend is going up.
```

**5. Laura Callahan**

```text
OK. Please bring me three options for Monday: hold Feb 1 with more contractor budget, move go-live to March 1, or hold Feb 1 and move mobile ordering to Phase 2. I need the cost of each.
```

**6. Michael Suyama**

```text
One more risk. I'm 50/50 between Horizon and the Atlas Chicago cutover until Dec 7. In early January I need about 5 days to connect the Atlas inventory API to Horizon, and that's the same week as Chicago cutover prep.
```

**7. Nancy Davolio**

```text
Good flag. Can Atlas lend us a Fabrikam developer for that week? @Michael Suyama can you ask Robert King today?
```

**8. Michael Suyama**

```text
Will do. I'll come back by Wednesday with an answer from Robert.
```

**9. Laura Callahan**

```text
What's the status of the payment gateway security review? We can't go live without it.
```

**10. Nancy Davolio**

```text
It's booked with the security team for December 9, with results due December 16. If they find anything critical, we need about two weeks to fix it.
```

**11. Laura Callahan**

```text
Has anyone confirmed whether Beacon still gets online points redemption if we move go-live to March?
```

**12. Nancy Davolio**

```text
Not yet. I'll check with Margaret Peacock before Monday.
```

**13. Nancy Davolio**

```text
Recap of actions: I'll cost the three go-live options by Friday (Nov 27). Michael will check Fabrikam developer availability with Robert by Wednesday. I'll confirm the Beacon redemption impact with Margaret before Monday. Laura, are you OK to take the options to the exec review on the 24th?
```

**14. Laura Callahan**

```text
Yes. My preference is option 3 if the numbers work. Let's go.
```

---

## ✅ What Copilot should find

Use this to check Copilot's summary in Exercise 1, Task 2. Your wording will differ, and that's fine.

| Copilot should pick up… | From the chat |
|---|---|
| **Key issue** | ERP order API arrived 10 days late; integration testing slips about two weeks |
| **Schedule impact** | UAT moves to January 11; the February 1 go-live is at risk |
| **Options** | Hold Feb 1 with more budget, move to March 1, or move mobile ordering to Phase 2 |
| **Risks** | Michael is shared with Atlas; payment security review results due December 16 |
| **Action items** | Nancy: cost the options by Nov 27. Michael: check Fabrikam availability by Wednesday. Nancy: confirm Beacon impact with Margaret |
| **Unanswered question** | Does Beacon keep online points redemption if go-live moves to March? |
| **Leaning** | Laura prefers option 3 if the numbers work |

---

> 🚀 **Next step:** Go back to [Exercise 1, Task 2](./Executives-Use-Case-Exercises.md#task-2-use-copilot-in-a-teams-chat-session-to-summarize-a-project-discussion) and open Copilot in the chat.
