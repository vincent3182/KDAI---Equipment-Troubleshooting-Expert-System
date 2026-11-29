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