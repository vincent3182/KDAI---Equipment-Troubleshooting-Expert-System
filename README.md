# KDAI---Equipment-Troubleshooting-Expert-System

(In Progress ) - Deadline 30th November

Equipment Troubleshooting Expert System - Vincent,  Laurentiu 

## Project overview

An expert system that's rule-based that daignoses common laptop faults. The user chooses the problem, answers yes/no quesetions which the system works out the most likely cause, recommends the next steps and explains what rules leds to its conclussion.

The system uses a knowledge base of 70+ rules which span across six problem areas. Backward chaining is used to figure out what questions to ask, and forward chaining to create a verdict from the asnwers.

## AI Technique

* **Rule-based reasoning (propositional logic):** knowledge is stored as IF–THEN rules in `data/rules.json`
* **Backward chaining:** works backwards from each possible diagnosis to decide which questions to ask, and never asks the same question twice
* **Forward chaining:** starts from the user's "yes" answers and keeps applying rules until nothing new can be worked out
* **Conflict resolution:** if two findings contradict each other, the one backed by stronger evidence is kept
* **Explanation:** every rule that fired is shown in plain English





## Required packages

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