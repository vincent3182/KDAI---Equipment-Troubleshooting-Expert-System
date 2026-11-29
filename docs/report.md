# Laptop Troubleshooting Expert System: Project Report

**AINL3001 Knowledge-Driven AI · Group project**
Vincent Mikalauskas and Laurentiu Codreanu · 30 November 2026

## 1. Introduction

When a laptop stops working, most people don't know what's wrong with it. A tech support person finds the problem by asking a series of simple questions, where each answer narrows down what the fault could be. We wanted to build a system that does the same thing.

Our project is a **rule-based expert system** that diagnoses common laptop problems. The user picks a type of problem, answers yes/no questions, and the system gives the most likely cause, tells them how to fix it, and explains how it reached that answer. It covers 6 problem areas (power, display, network, performance, storage, and keyboard/touchpad) and can diagnose 23 different faults.

We chose a rule-based approach because troubleshooting knowledge is naturally written as IF–THEN rules. For example: *if the laptop won't turn on, the charger is plugged in and the charging light is off, then no power is reaching the laptop.* Rules are also easy to read, check and explain, which matters because the user should be able to see why the system gave its answer.

This report explains how we set up the problem, how the knowledge is stored, how the system reasons, how we tested it, the challenges we faced, and what we would improve.


## 2. Problem formulation (AIMA approach)

*TODO ()*

## 3. Knowledge base design

*TODO ()*


## 4. Backward chaining: choosing the questions

We use **backward chaining** to decide which questions to ask. It's goal-driven: instead of asking every question, it starts from a possible diagnosis and works backwards through the rules to find only the questions that could prove it.

For each diagnosis in the chosen area, the `backward_chain` function looks for a rule that concludes it and tries to prove each of that rule's conditions. If a condition is itself the conclusion of another rule, the function calls itself on that condition (recursion). If the condition is a question, it asks the user. If one rule fails, it tries the next rule with the same conclusion.

We made three design decisions to keep the number of questions low:

- **A shared notebook of answers.** Every answer is saved in a dictionary that all the diagnoses share. Before asking anything, the function checks the notebook, so the same question is never asked twice, even if several diagnoses need it.
- **Stop at the first "no".** All conditions in a rule must be true, so as soon as one answer is "no", there is no point checking the rest of that rule. The function stops and moves on to the next rule.
- **Only the chosen area.** The user picks an area first, so the system only tries to prove the diagnoses in that area, not all 23.

Together these mean the user answers 5.5 questions on average instead of 48.