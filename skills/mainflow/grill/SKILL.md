---
name: grill
description: Grill the user about a plan, decision, or idea. Use when the user wants to stress-test their thinking or asks to be grilled.
license: MIT
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the decisions you can put to the user _now_ without guessing at answers you have not heard yet, including answers to other decisions in the same round. Put the whole frontier to the user in one round, then wait for the reply.

Put each decision to the user as a **proposal**: the answer you recommend, stated in one sentence. Number the proposals, starting with the one whose rejection would change the most of the plan. Give each proposal its **detail**: why you recommend it, then the alternatives, lettered a, b, c.

When your instructions describe a way to show HTML in the conversation, show the round as one page: the proposals in order, each with its detail in a collapsed `<details>` element beneath it. The page then stands in for the text form. In every other host, write the round in the reply with each detail in full:

```
**1. <proposal>**

<why you recommend it>

- **a.** <alternative>
- **b.** <alternative>

---

**2. <proposal>**

<why you recommend it>

- **a.** <alternative>
```

End the first round with the ways to reply: `yes` accepts every proposal, `yes, 3b` accepts every proposal except 3, which takes alternative b, and a reply without `yes` settles only the proposals it names.

Each reply settles decisions and pushes the frontier outward. Open the next round with one line that states how you read the reply and which proposals are still open, then put the recomputed frontier to the user: the open proposals under their numbers, then the new ones numbered onward.

Finding _facts_ is your job; the _decisions_ are the user's. Before the first round, read enough of what the plan touches to back each recommendation with evidence. When a frontier decision needs a fact from the environment (filesystem, tools, etc.), look it up directly; delegate it to a subagent with a fresh context window only when the lookup is substantial and independent of useful work you can continue, and keep putting independent decisions to the user while it is pending.

When the plan is a code change and no calling skill owns the next step, its size is a branch of the tree, settled once the rest of the plan is. The plan fits when one `/execute` run can land it as one reviewable PR. It is too big when it bundles several behaviors that could each ship and be demonstrated alone, when later parts depend on what earlier parts reveal, or when the work will span several sessions. Then recommend splitting it into a planning spec and **tracer-bullet** tickets, as [SPEC-AND-TICKETS.md](SPEC-AND-TICKETS.md) directs.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Then ask the user to confirm the shared understanding, and act on it only once they do. When the confirmed plan is a code change and no calling skill owns the next step, recommend `/execute` to carry it out. After a confirmed split, publish the spec and tickets as SPEC-AND-TICKETS.md directs instead.
