# Week 1 — Prompting for Effective LLM Reasoning

## Overview

This week, I learned the fundamentals of prompting and how prompting contributes to effective AI agents. I also explored role-based prompting, agent persona evaluation, and reasoning techniques such as Chain-of-Thought and ReAct.

## Topics Covered

- AI agents and their core components
- Prompting and prompts
- Prompting in Agentic AI
- Role-based prompting
- Evaluating agent personas
- Implementing role-based prompting with Amazon Bedrock Playground
- Chain-of-Thought prompting
- ReAct prompting

## Key Concepts

### AI Agents

An AI agent is an intelligent system that can perceive information, make decisions, and take actions to achieve a specific goal.

The main components I learned are:

1. LLM
2. Tools
3. Instructions
4. Memory
5. Orchestration layer

### Prompting

Prompting is the process of guiding an LLM using instructions, context, examples, or other information.

A prompt is the actual set of instructions or information provided to the LLM.

### Role-Based Prompting

Role-based prompting is a technique in which an LLM is assigned a specific role or persona to guide its behavior, tone, perspective, and style.

The main components of a role-based prompt include:

- Role
- Task
- Context
- Examples
- Output format

### System and User Prompts

I learned that system prompts provide higher-level instructions and constraints, while user prompts contain requests or instructions provided by the end user.

### Evaluating Agent Personas

I learned that agent personas can be evaluated using:

- Ground-truth sets
- Consistency
- Persona adherence
- Simple metrics
- Robustness testing

Evaluation helps determine whether an agent consistently produces outputs that meet the desired criteria.

## Practical Exercise

I implemented role-based prompting using Amazon Bedrock Playground by creating a technical documentation assistant.

I gave the assistant the role of an experienced technical writer who creates engineering notes for software engineers.

I specified the:

- Role
- Task
- Output format
- Constraints

The assistant was designed to edit and improve rough engineering notes produced by another engineering team.

I then compared my implementation with the provided solution.

## Chain-of-Thought and ReAct

Chain-of-Thought prompting is a technique that guides an LLM through complex reasoning tasks.

ReAct combines reasoning with actions and observations, making it useful for tasks where an agent needs to interact with tools or its environment.

## Key Takeaways

1. AI agents combine an LLM with other components such as tools, instructions, memory, and orchestration.
2. Effective prompting helps guide an LLM toward useful and relevant outputs.
3. Role-based prompting can guide an LLM's tone, perspective, and behavior.
4. Agent outputs should be evaluated across different inputs rather than judged from a single response.
5. ReAct combines reasoning with actions and observations.

## Reflection

Week 1 helped me understand that AI agents are more than just chatbots. They combine language models with instructions, tools, memory, and orchestration to accomplish tasks.

I also learned that effective prompting is an important part of guiding an AI agent's behavior and output.

I am looking forward to applying these concepts as I progress toward building AI agents on AWS.

---

**Program:** AWS AI & ML Scholars — Future AWS Agent Developer  
**Week:** 1  
**Date:** August 2026
