+++
title = "Building with AI: what to learn vs. what to delegate"
date = 2026-12-04
summary = ""  # TODO: one line for the index page, meta description, and feed
tags = ["ai", "go", "security"]
draft = true
+++

*Length: keep it short.*

*Core idea, up top: at the start of every project, decide what it's for. Am I here to learn this, or do I just need the result? That one choice changes how you use AI.*

*Audience: both newcomers confused by the landscape (where I'm coming from) and experienced engineers (use your expertise to analyze agent code). Goal: learn the fundamentals first, then use agents to write code you actually understand. Not a brand-new idea. Watch that "both" doesn't make it too broad.*

## Three projects, three answers

- ***Spindle:*** *RSS app in WebAssembly. Works, I use it daily to track feeds. Nothing fancy, but cool, and built fast. I just needed the result.*
- ***Gil's Garage (this blog):*** *an agent helped write the Go, but I went slower on purpose and tried to understand the code.*
- ***Advent of Code:*** *now actually writing Go myself. This is where the learning really happens.*

## Why agents don't help me learn

- *Multi-agent, long-running tools (e.g. Rex, a terminal multiplexer I could drive agents from my phone with) are genuinely cool. But if my goal is to learn Go, they don't help: the agent writes everything and I only see the result.*
- *For most people, agents aren't the answer. You can ship things, but you give up real skill and the ability to think critically about the underlying tech.*
- *If you're an engineer or in security, you need to understand that stuff. It had been slipping for me, so I went back to square one.*

### Using AI as a tutor instead

- *Still use Claude / Claude Code to nudge me along and learn faster, but it's a tough balance because it can just hand you the answer.*
- *Use it as a Socratic tutor, and don't let it produce all your code.*
- *My setup: skills like the grill-me skill and Jane Street's Socratic tutor skill. They keep the agent from handing over answers and make it walk me through learning instead.*

## The decision at the start

- *Is this throwaway? Do I want to read this code?*
- *Or is the goal spec-driven development, where I don't read the code?*
- *Either way I still want secure code, but how you verify it is very different when you can't vouch for having read and understood it.*

### Revisit the call

- *The throwaway-or-learn decision isn't one-time. Projects drift: Spindle started as a toy and is now a daily driver.*
- *Re-decide once something becomes load-bearing or faces the internet.*

## Verifying code you didn't read

*Strongest point: lean into this section.*

- *Use as many approaches as you can: CI steps, scanners, tests, and reading secrets/auth by hand. How much you can read depends on the codebase.*
- *Put tools on top of the repo: Dependabot, static analysis / scanners. TODO: pull concrete examples to reference.*
- *Reading AI-written PRs is hard; at work there are PRs thousands of lines long. AI can review a PR, but that isn't really checking style or security; you need something on top of it.*
- *Spec-driven development, with security best practices written into CLAUDE.md.*
- *Visual codebase explainers help with understanding, but are they useful when agents keep changing the code?*
- *Open problem: the agent writes a lot of the tests too. How do you make sure the tests are actually useful? Could Go help here, e.g. with table-driven tests? (Not my area of expertise.)*

## Wrap-up

- *Brief nod only (not scope creep): just finished* A Philosophy of Software Design *(Ousterhout). Strategic vs. tactical programming: an agent shipping fast without design investment is a lot like a "tactical tornado". More in a follow-up post.*
- *Sign-off.*

### Currently
- **Reading:** *TODO*
- **Studying:** *TODO*
- **Listening:** *TODO*

#### A note about AI use
*TODO*
