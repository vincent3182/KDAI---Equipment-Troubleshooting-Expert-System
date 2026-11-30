# KDAI---Equipment-Troubleshooting-Expert-System

(In Progress ) - Deadline 30th November

Equipment Troubleshooting Expert System - Vincent,  Laurentiu 

## Project overview

An expert system that's rule-based that diagnoses common laptop faults. The user chooses the problem, answers yes/no quesetions which the system works out the most likely cause, recommends the next steps and explains what rules leds to its conclussion.

The system uses a knowledge base of 70+ rules which span across six problem areas. Backward chaining is used to figure out what questions to ask, and forward chaining to create a verdict from the asnwers.

## AI Technique

* **Rule-based reasoning (propositional logic):** knowledge is stored as IF–THEN rules in `data/rules.json`
* **Backward chaining:** works backwards from each possible diagnosis to decide which questions to ask, and never asks the same question twice
* **Forward chaining:** starts from the user's "yes" answers and keeps applying rules until nothing new can be worked out
* **Conflict resolution:** if two findings contradict each other, the one backed by stronger evidence is kept
* **Explanation:** every rule that fired is shown in plain English

## Knowledge Base

The knowledge base is stored in `data/rules.json` and has five parts:
 
* **Areas:** the six problem areas the user can choose from: power, display, network, performance, storage, and audio/input
* **Questions:** yes/no questions the user answers. A "yes" adds that fact to what the system knows
* **Rules:** IF all the facts in a rule's `"if"` list are known, THEN its `"then"` fact is added
* **Diagnoses:** the final answers. Each one has a cause, a priority and a `conflicts_with` list
* **Recommendations:** the advice shown to the user, reached through their own rules.

**Size:** 48 questions, 71 rules, 23 diagnoses and 24 recommendations.

 
| Area | Questions | Rules | Diagnoses |
|---|---|---|---|
| Power | 11 | 9 | 4 |
| Display | 8 | 7 | 4 |
| Network | 8 | 8 | 5 |
| Performance | 6 | 4 | 2 |
| Storage | 6 | 6 | 3 |
| Audio/input | 9 | 11 | 5 |
 
**How the rules work:**
 
* **Chains:** rules link up in steps of question → finding → diagnosis → recommendation. For example: won't turn on + charger plugged in + charging light off → no power reaching the laptop (P2) → + the socket works for other devices → faulty charger (P3) → replace the charger (R2)
* **AND:** every condition in a rule must be known before it fires
* **OR:** two rules with the same conclusion give two routes to it. For example, P3 and P4 both conclude `faulty_charger`
* **Rule IDs:** P (power), D (display), N (network), S (performance), T (storage) and A (audio/input) for findings and diagnoses, and R for recommendations
**Priorities:**
 
* Every diagnosis has a priority from 1 to 5, and the most urgent is shown first
* More than one diagnosis can be found at once
* Safety risks rank highest: a swollen battery is 5 (fire risk), and water damage and a failing drive are 4
**Conflicts (`conflicts_with`):**
 
* A diagnosis can list facts that contradict it. For example, `flat_battery` conflicts with `laptop_has_power`
* If both are found, the one with **stronger evidence** is kept. Evidence strength is the number of conditions in the rule that concluded it
* If the evidence is equal, both are kept and the user is warned that the system could not decide
**Validation:** `validate_knowledge_base` checks that:
 
* every rule condition is a question or another rule's conclusion
* no question is also concluded by a rule
* every diagnosis and recommendation can be reached by a rule
* every `conflicts_with` name exists
* every rule ID is unique

## System architecture
 
The system works in five steps:
 
1. **Choose an area:** the user picks a problem area from the menu
2. **Ask questions (backward chaining):** for each diagnosis in that area, highest priority first, the system works back through the rules and asks only the questions it needs
3. **Work out what follows (forward chaining):** the "yes" answers are run through the rules, and every rule that fires is recorded
4. **Ask follow-up questions (backward chaining):** extra questions some recommendations need, such as the laptop's age
5. **Resolve conflicts and explain:** forward chaining runs again, conflicting diagnoses are resolved, and the fired rules are turned into an explanation
**Which file does what:**
 
| File | Job |
|---|---|
| `data/rules.json` | The knowledge base: questions, rules, diagnoses and recommendations |
| `src/knowledge_base.py` | Loads `rules.json` and checks it for mistakes |
| `src/backward_chaining.py` | Decides which questions to ask |
| `src/forward_chaining.py` | Forward chaining with a rule trace, finds diagnoses and recommendations, and resolves conflicts |
| `src/expert_system.py` | Joins everything into the five steps |
| `src/explanation.py` | Turns the fired rules into a plain-English explanation |
| `src/main.py` | The command-line menu the user interacts with |
 
```mermaid
flowchart LR
    U[User] --> M[main.py]
    M --> E[expert_system.py]
    E --> B[backward_chaining.py]
    E --> F[forward_chaining.py]
    E --> X[explanation.py]
    B --> K[knowledge_base.py]
    F --> K
    K --> J[(data/rules.json)]
```

## Required Packages

The system uses Python's standard library. The only package needed is pytest, for running the tests


## Installation

You need **Python 3** installed.

1. Clone the repository:
   ```bash
   git clone https://github.com/vincent3182/KDAI---Equipment-Troubleshooting-Expert-System.git
   cd KDAI---Equipment-Troubleshooting-Expert-System
   ```
2. Install pytest (only needed to run the tests):
   ```bash
   python3 -m pip install -r requirements.txt
   ```


## How to run

Run all commands from the main project folder.

**Run the expert system:**
```bash
python3 -m src.main
```
Pick a problem area by typing its number, then answer each question with `y` or `n`.

**Run the tests:**
```bash
python3 -m pytest -v
```

**Show the evaluation table** (accuracy and average questions asked):
```bash
python3 -m tests.test_scenarios
```

> **Note:** use the commands above rather than the VS Code ▷ Run button. The Run button starts Python inside the `src` folder, so imports like `from src.expert_system import diagnose` fail with `ModuleNotFoundError: No module named 'src'`.


## Example output

Choosing **1 (power)** and answering as someone whose charger is broken:

```text
==================================================
RESULTS
==================================================

Likely cause:
  The charger is probably faulty: the wall socket works, but no power reaches the laptop.

What to do:
  - Try a different compatible charger. If that works, replace the original charger.

Questions asked: 9

How I reached this answer:

Step 1. Rule P2: because
   - You said YES to "Does the laptop fail to turn on when you press the power button?"
   - You said YES to "Is the charger plugged into both the laptop and the wall socket?"
   - You said YES to "Is the charging light (on the laptop or the charger) off?"
   so we concluded: no power reaching laptop

Step 2. Rule P3: because
   - no power reaching laptop
   - You said YES to "Does another device (like a phone charger) work in the same wall socket?"
   so we concluded: The charger is probably faulty: the wall socket works, but no power reaches the laptop.

Step 3. Rule R2: because
   - The charger is probably faulty: the wall socket works, but no power reaches the laptop.
   so we concluded: recommend replace charger
```

When two findings contradict each other, the system also explains which one it dropped, for example:

```text
Note: Dropped flat_battery: laptop_has_power has stronger evidence.
```

## Testing and evaluation

There are **24 automated tests** (run with `python3 -m pytest -v`), and all of them pass:

| Test file | What it checks | Tests |
|---|---|---|
| `tests/test_backward_chaining.py` | questions are asked and saved, never asked twice, chains are followed, and checking stops after the first "no" | 7 |
| `tests/test_forward_chaining.py` | rules fire in chains, the user's answers aren't changed, priorities, recommendations and conflict resolution | 8 |
| `tests/test_knowledge_base.py` | the validator finds no mistakes in our rules, and catches typos, repeated IDs and unreachable diagnoses | 6 |
| `tests/test_scenarios.py` | the whole system, run with 24 pretend users | 3 |

**Scenario results** (`python3 -m tests.test_scenarios`): 24 pretend users, one for each of the 23 diagnoses plus one who answers "no" to everything.

| Measure | Result |
|---|---|
| Correct diagnosis | **24 / 24 (100%)** |
| Average questions asked | **5.5** |
| Most questions asked | **9** (faulty charger) |


## Team contributions

| Vincent Mikalauskas | Laurentiu Codreanu | Both |
|---|---|---|
| Knowledge base (`data/rules.json`): 71 rules across 6 areas | Backward chaining (`src/backward_chaining.py`) | Project proposal |
| Loading and validating the knowledge base (`src/knowledge_base.py`) | Explanation of fired rules (`src/explanation.py`) | README |
| Forward chaining, diagnoses and recommendations (`src/forward_chaining.py`) | Expert system pipeline (`src/expert_system.py`) | Report |
| Priorities and conflict resolution (`src/forward_chaining.py`) | Command-line interface (`src/main.py`) | Presentation slides |
| Tests for forward chaining and the knowledge base | Tests for backward chaining and whole-system scenarios | |

The full history of who wrote what is in the Git commit log.


## Use of AI tools

We used Claude (an AI assistant by Anthropic) as a support tool during this project. We used it to:

- explain concepts such as backward and forward chaining
- help plan the project and split the work
- explain code concepts

We typed, ran, tested and committed all of the work ourselves, and checked that we understand and can explain every part of it.