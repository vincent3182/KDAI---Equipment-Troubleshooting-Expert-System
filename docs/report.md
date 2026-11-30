# Laptop Troubleshooting Expert System: Project Report

**AINL3001 Knowledge-Driven AI · Group project**
Vincent Mikalauskas and Laurentiu Codreanu · 30 November 2026

## 1. Introduction

When a laptop stops working, most people don't know what's wrong with it. A tech support person finds the problem by asking a series of simple questions, where each answer narrows down what the fault could be. We wanted to build a system that does the same thing.

Our project is a **rule-based expert system** that diagnoses common laptop problems. The user picks a type of problem, answers yes/no questions, and the system gives the most likely cause, tells them how to fix it, and explains how it reached that answer. It covers 6 problem areas (power, display, network, performance, storage, and keyboard/touchpad) and can diagnose 23 different faults.

We chose a rule-based approach because troubleshooting knowledge is naturally written as IF–THEN rules. For example: *if the laptop won't turn on, the charger is plugged in and the charging light is off, then no power is reaching the laptop.* Rules are also easy to read, check and explain, which matters because the user should be able to see why the system gave its answer.

This report explains how we set up the problem, how the knowledge is stored, how the system reasons, how we tested it, the challenges we faced, and what we would improve.


## 2. Problem formulation (AIMA approach)

Following the AIMA-inspired framework from our labs, we described the problem like this:

| AIMA element | In our system |
|---|---|
| **Problem formulation** | Find the most likely cause of a laptop fault in the area the user chose, using as few questions as possible |
| **State** | The set of facts known so far: the user's yes/no answers, plus every fact worked out from them by the rules |
| **Actions** | Ask the user a yes/no question, or fire a rule whose conditions are all true (which adds its conclusion to the state) |
| **Goal condition** | A diagnosis for the chosen area has been proven (or every option has been ruled out), and its recommendation is reached |
| **Knowledge representation** | Propositional facts and IF–THEN rules, stored in `data/rules.json` |
| **Reasoning mechanism** | Backward chaining to choose which questions to ask, forward chaining to work out all the conclusions, then conflict resolution and priorities to pick the answer |

The state only ever grows: a fact is never removed once it's known. This keeps the reasoning simple and makes it easy to explain, because every conclusion can be traced back to the answers that caused it.


## 3. Knowledge base design


All of the system's knowledge is stored in one JSON file, `data/rules.json`, which is kept separate from the code. This means rules can be added or changed without touching the Python code. The knowledge base has five parts: **areas**, **questions**, **rules**, **diagnoses** and **recommendations**. In total there are 48 questions, 71 rules, 23 diagnoses and 24 recommendations.

**Rules as chains.** The feedback on our proposal said our scope was too narrow and that we should aim for real diagnostic chains rather than many one-step rules. So we added two more areas (performance and storage), and designed the rules to build on each other: question → in-between finding → diagnosis → recommendation. For example, rule P2 concludes `no_power_reaching_laptop`, rule P3 uses that finding to conclude `faulty_charger`, and rule R2 turns that into a recommendation. 17 of the 23 diagnoses go through an in-between finding like this. All conditions in a rule must be true (AND), and two rules with the same conclusion give two different routes to it (OR), like P3 and P4 both concluding `faulty_charger`.

**Priorities.** Each diagnosis has a priority from 1 to 5, so that the most urgent problem is shown first. Safety risks get the highest priority: a swollen battery is 5 because of the fire risk, and water damage and a failing drive are 4.

**Conflicts.** Each diagnosis has a `conflicts_with` list of facts that contradict it. For example, `flat_battery` conflicts with `laptop_has_power`, because if the lights or fan come on, the battery can't be completely flat.

**Validation.** With 71 rules it's easy to make a typo that silently breaks a chain. So we wrote `validate_knowledge_base`, which checks that every rule condition is a question or another rule's conclusion, that no question is also concluded by a rule, that every diagnosis and recommendation can be reached, that every `conflicts_with` name exists, and that every rule ID is unique. It finds no errors in our final knowledge base.



## 4. Backward chaining: choosing the questions

We use **backward chaining** to decide which questions to ask. It's goal-driven: instead of asking every question, it starts from a possible diagnosis and works backwards through the rules to find only the questions that could prove it.

For each diagnosis in the chosen area, the `backward_chain` function looks for a rule that concludes it and tries to prove each of that rule's conditions. If a condition is itself the conclusion of another rule, the function calls itself on that condition (recursion). If the condition is a question, it asks the user. If one rule fails, it tries the next rule with the same conclusion.

We made three design decisions to keep the number of questions low:

- **A shared notebook of answers.** Every answer is saved in a dictionary that all the diagnoses share. Before asking anything, the function checks the notebook, so the same question is never asked twice, even if several diagnoses need it.
- **Stop at the first "no".** All conditions in a rule must be true, so as soon as one answer is "no", there is no point checking the rest of that rule. The function stops and moves on to the next rule.
- **Only the chosen area.** The user picks an area first, so the system only tries to prove the diagnoses in that area, not all 23.

Together these mean the user answers 5.5 questions on average instead of 48.


## 5. Forward chaining and conflict resolution

Once the questions are answered, we use **forward chaining** to work out every conclusion. It's data-driven: it starts from the facts the user said "yes" to, and keeps looping over the rules. Any rule whose conditions are all known fires, and its conclusion is added to the facts. This repeats until a full pass adds nothing new. Every rule that fires is recorded in order, which is what the explanation uses later.

**Why use both chaining methods?** Backward chaining is good at asking only the questions needed, but forward chaining is better at finding *everything* that follows from the answers, including in-between findings, every diagnosis and the recommendations. Using backward chaining for asking and forward chaining for reasoning gives us the strengths of both, so our system is a **hybrid**.

**Finding the diagnoses.** After forward chaining, `find_diagnoses` picks out the facts that are diagnoses and sorts them by priority, most urgent first. `find_recommendations` picks out the recommendations that were reached.

**Conflict resolution.** Sometimes two findings contradict each other, for example when a user's answers support both `flat_battery` and `laptop_has_power`. To decide which to keep, we compare their **evidence strength**: the number of conditions in the rule that concluded each one. A rule that needed more matching answers is stronger evidence. The stronger one is kept and the other is dropped, and if it's a tie, both are kept. Either way the user is shown a note explaining what happened, for example: *"Dropped flat_battery: laptop_has_power has stronger evidence."*



## 6. Explanation and the full pipeline

An expert system should be able to explain its answers, not just give them. Because forward chaining records which rules fired, `explanation.py` can turn each one into plain English. For each rule, it shows the questions the user said yes to (using the question text from the knowledge base) and what the system concluded. Diagnoses are shown with their cause sentence instead of their internal name. This lets the user check the reasoning step by step.

`expert_system.py` joins all the parts into our five-step pipeline:

1. The user picks a problem area (`main.py`)
2. Backward chaining asks the questions (`backward_chaining.py`)
3. Forward chaining works out new facts from the "yes" answers (`forward_chaining.py`)
4. Diagnoses are found, conflicts are resolved, and the most urgent diagnosis is picked (`forward_chaining.py`)
5. The cause, the recommendations and the explanation are shown (`explanation.py`, `main.py`)

We kept each step in its own file so that the two of us could work on different parts at the same time, and so that each part could be tested on its own. The `diagnose` function takes the "ask" function as an input. In the real program this is the user typing y/n, and in the tests it's a pretend user, so the whole system can be tested automatically.


## 7. Testing and evaluation

We wrote **24 automated tests** with pytest, and all of them pass:

| Test file | What it checks | Tests |
|---|---|---|
| `test_backward_chaining.py` | answers are saved, no question is asked twice, chains are followed, the next rule is tried, and checking stops after the first "no" | 7 |
| `test_forward_chaining.py` | rules fire in chains, the input isn't changed, priorities, recommendations and conflict resolution | 8 |
| `test_knowledge_base.py` | the validator passes our rules and catches typos, repeated IDs and unreachable diagnoses | 6 |
| `test_scenarios.py` | the whole system with pretend users | 3 |

The backward chaining tests use a tiny made-up knowledge base about the weather, so we know exactly which questions should be asked. This made it easy to check things like "cold is never asked once rainy is no".

To evaluate the whole system, we created **24 scenarios**: one pretend user for each of the 23 diagnoses, plus one who answers "no" to everything. Each pretend user only says "yes" to the facts for their fault.

| Measure | Result |
|---|---|
| Correct diagnosis | 24 / 24 (100%) |
| Average questions asked | 5.5 |
| Most questions asked | 9 (faulty charger) |

The 100% result shows that every diagnosis can be reached and that the system doesn't invent a diagnosis when there is no evidence. However, these are clean, made-up users who answer perfectly, so this result shows the reasoning works correctly, not how well it would do with real people who might answer unsure or wrongly (see Section 9).


## 8. Challenges

**Laurentiu**

- **Understanding recursion in backward chaining.** At first it was hard to follow how the function calls itself for in-between facts. Writing small tests with a weather example helped me see exactly which questions were asked and in what order.
- **Making two people's code fit together.** Vincent's forward chaining returns the fired rules as IDs (like `"P3"`), but my explanation code first expected the full rule. I added a `find_rule` function to look up each rule by its ID, so the two parts work together.
- **Handing over from backward to forward chaining.** Backward chaining produces a dictionary of yes and no answers, but forward chaining needs a set of known facts. I wrote `yes_answers` to pass only the "yes" facts across.
- **Git.** Working on the same files at the same time caused merge conflicts, and once a README section was lost during a merge and had to be added again. We learned to always pull before working and to take turns on shared files.


**Vincent**

- **Turning one-step rules into real chains.** Our first rules mostly went straight from questions to a diagnosis. After the proposal feedback, I redesigned them so they build up through in-between findings, which meant planning the rules for each area much more carefully.
- **Keeping fact names consistent.** A rule only connects to another rule if the fact names match exactly, and with 71 rules one typo would silently break a chain. This is why I wrote the validator, which checks every name.
- **Choosing how to resolve conflicts.** We had to decide how the system should pick between two contradicting findings. We chose evidence strength (the number of conditions) because it's simple to explain and test, even though it isn't perfect.


## 9. Limitations and future work

- **Yes or no only.** Users can't answer "not sure", and every rule is treated as 100% certain. Adding certainty factors would let the system handle uncertain answers and give a confidence level with each diagnosis.
- **It asks about the whole area.** The system tries to prove every diagnosis in the chosen area, so some cases need up to 9 questions. Asking about the most urgent diagnoses first and stopping once one is proven would reduce the number of questions.
- **Only the top diagnosis is shown.** Several diagnoses can be found at once, but only the most urgent one's cause is shown to the user.
- **Simple evidence score.** Evidence strength just counts conditions, so a rule with more conditions always wins, even if a shorter rule is more reliable. Giving each rule its own weight would be fairer.
- **No loop check.** Our rules currently contain no loops, but the validator doesn't check for them. If someone added rules where A needs B and B needs A, backward chaining would recurse forever.
- **Tested with pretend users only.** The next step would be testing the system with real people and real faulty laptops, and adding more areas, such as printers or software problems.


## 10. Conclusion

We built a working rule-based expert system that diagnoses 23 laptop faults across 6 areas. It combines backward chaining, to ask only the questions it needs, with forward chaining, to work out every conclusion. It uses priorities and conflict resolution to pick the best answer, and explains every step in plain English. In testing, it diagnosed all 24 scenarios correctly with an average of 5.5 questions. The project helped us understand how knowledge representation and different reasoning methods fit together in a real AI system.

## Use of AI tools

We used Claude (an AI assistant by Anthropic) as a support tool to explain concepts, help plan the work, and explain code concepts. We typed, ran, tested and committed all of the work ourselves, and we can explain every part of it.