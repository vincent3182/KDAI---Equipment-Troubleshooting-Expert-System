---
marp: true
theme: default
paginate: true
style: |
  section { font-size: 24px; }
---

# Laptop Troubleshooting Expert System

A rule-based system that asks the right yes/no questions, finds the likely fault, and explains every step of its reasoning.

**AINL3001 Knowledge-Driven AI · Group project**
Vincent Mikalauskas & Laurentiu Codreanu · 30 November 2026


---

## What problem are we solving?

When a laptop breaks, most people don't know what's wrong with it.

Our system asks simple **yes/no questions** and works out the most likely problem, just like a tech support person would.

It can help with **6 types of problems** and knows about **23 different faults**:

| Type of problem | For example |
|---|---|
| Power | Laptop won't turn on or won't charge |
| Screen | Screen is black, cracked, dim or flickering |
| Wi-Fi | Can't connect, or the internet keeps dropping |
| Speed | Laptop is slow, loud or getting hot |
| Storage | Disk is full or the laptop won't start up |
| Keyboard & touchpad | Keys or touchpad stopped working |

---
## How we set up the problem

We described the problem in terms of what the system knows, what it can do, and what it's trying to reach:

| Term | What it means in our project |
|---|---|
| **State** | Everything we know so far: the user's yes/no answers, plus anything we worked out from them |
| **Actions** | Ask the user a question, or use a rule when all its conditions are true |
| **Goal** | Find out what's wrong with the laptop and tell the user how to fix it |
| **Knowledge** | Facts and IF–THEN rules, saved in `data/rules.json` |
| **Reasoning** | Backward chaining picks the questions, forward chaining works out the answer |

---
## The knowledge base

Everything the system knows is saved in one file: `data/rules.json`

- **71** IF–THEN rules
- **48** yes/no questions
- **23** diagnoses (things that can be wrong)
- **24** recommendations (how to fix them)

A rule looks like this:

```json
{"id": "P3",
 "if": ["no_power_reaching_laptop", "socket_works_for_other_devices"],
 "then": "faulty_charger"}
```

Each diagnosis also has a **priority** (1–5, how urgent it is) and a list of facts it **conflicts with**.

---

## Rules build on each other

Our rules don't just jump straight to an answer. They build up step by step:

| Step | Rule | What we now know |
|---|---|---|
| 1 | (user's answers) | Won't turn on, charger plugged in, charging light off, socket works |
| 2 | **P2** | No power is reaching the laptop |
| 3 | **P3** | The charger is faulty (the diagnosis) |
| 4 | **R2** | Try a different charger (the recommendation) |

**17 of our 23 diagnoses** are built up through a middle step like this.


---

## How the system works: 5 steps

| Step | What happens | File |
|---|---|---|
| 1 | The user picks a type of problem | `main.py` |
| 2 | Backward chaining asks only the questions it needs | `backward_chaining.py` |
| 3 | Forward chaining works out new facts from the answers | `forward_chaining.py` |
| 4 | Find the diagnoses, sort out any conflicts, pick the most urgent | `forward_chaining.py` |
| 5 | Show the cause, the fix and the explanation | `explanation.py` |

`expert_system.py` runs the 5 steps in order. `knowledge_base.py` loads and checks the rules.


---

## Step 2: Backward chaining (choosing the questions)

The system starts from a **possible fault** and works backwards to see which questions would prove it.

- **Only asks what it needs:** for each possible fault, it follows the rules back to the questions
- **Never asks twice:** every answer is saved, so if two faults need the same question, it's only asked once
- **Stops early:** as soon as one answer is "no", it stops checking that rule

So the user only answers **5.5 questions on average**, instead of all 48.

---

## Steps 3 and 4: Forward chaining (working out the answer)

- **Forward chaining:** start from the user's "yes" answers and keep using every rule that fits, until nothing new can be worked out. Every rule that fires is written down in order.
- **Priority:** each diagnosis has a priority from 1 to 5. If more than one is found, the most urgent one comes first.
- **Conflicts:** if two findings contradict each other, we keep the one with **stronger evidence** (the rule with more conditions). If it's a tie, we keep both.

Example: if the user says "on battery only" **and** "the lights come on":
`Note: Dropped flat_battery: laptop_has_power has stronger evidence.`


---

## Step 5: Every answer explains itself

The system shows **why** it reached its answer, rule by rule:

```text
Likely cause:
  The charger is probably faulty: the wall socket works, but no power reaches the laptop.

What to do:
  - Try a different compatible charger. If that works, replace the original charger.

How I reached this answer:
Step 1. Rule P2: because
   - You said YES to "Does the laptop fail to turn on...?"
   - You said YES to "Is the charger plugged in...?"
   - You said YES to "Is the charging light off?"
   so we concluded: no power reaching laptop
Step 2. Rule P3: because ...
```


---

# Live demo

Let's fix a laptop that won't turn on.

`python3 -m src.main`

Pick **1 (Power)**, then answer: **y, n, y, y, y**, and **n** to the rest.


---

## Testing: how we know it works

**24 automated tests** (pytest), all passing:

| Test file | What it checks | Tests |
|---|---|---|
| `test_backward_chaining.py` | questions are asked correctly, never twice, and it stops early | 7 |
| `test_forward_chaining.py` | rules chain, priorities, conflicts | 8 |
| `test_knowledge_base.py` | the checker spots mistakes in the rules | 6 |
| `test_scenarios.py` | the whole system with 24 pretend users | 3 |

**Results with 24 pretend users** (one for every fault, plus one who says no to everything):
- **100%** got the right diagnosis
- **5.5** questions asked on average (9 at most)

---

## Challenges we faced

- **Turning simple rules into real chains:** the proposal feedback asked for this, so we redesigned the rules to build up step by step
- **Keeping 71 rules consistent:** one typo breaks a chain, so we wrote a validator to check every name
- **Making our two parts fit together:** forward chaining gives rule IDs, so the explanation looks each rule up by its ID
- **Contradicting answers:** we had to decide which finding to keep, and chose the one with stronger evidence
- **Git merge conflicts:** we learned to pull first and take turns on shared files



---

## What we would improve

- **Only yes or no:** users can't say "not sure". We could add certainty levels so the system can handle uncertain answers.
- **Asks about the whole area:** it checks every fault in the chosen area. Asking about the most urgent faults first and stopping early would cut down the questions.
- **Simple evidence score:** "stronger evidence" just means the rule with more conditions. Giving each rule its own weight would be fairer.

---

## Who did what

| Vincent | Laurentiu | Both |
|---|---|---|
| Knowledge base (71 rules, 6 areas) | Backward chaining | Proposal |
| Loading and checking the rules | Explanation | README |
| Forward chaining | Expert system (joining the steps) | Report |
| Priorities and conflict resolution | Command-line interface | Presentation |
| Forward chaining and knowledge base tests | Backward chaining and scenario tests | |

**Use of AI:** we used Claude (an AI assistant) to help explain concepts, plan the work and suggest code. We typed, tested and committed everything ourselves, and we can explain every line. This is also stated in our README and report.

# Thank you! Any questions?
