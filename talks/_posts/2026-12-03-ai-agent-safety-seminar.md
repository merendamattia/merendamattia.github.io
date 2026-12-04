---
layout: talk
kind: Seminar
title: "Seminar on AI Agent Safety"
description: "A University of Parma seminar on AI agent autonomy, verification, and human oversight, with the original interactive presentation in Italian."
tags:
  - teaching
  - AI Agents & Autonomous Systems
venue: "University of Parma"
location: "Parma, Italy"
when: "December 3, 2026"
---

I gave the seminar *Sicurezza degli agenti AI: autonomia, verifica e controllo umano* as part of the University of Parma’s Computer Science seminar series. We followed a change to a book catalogue from the initial request to the pull request. Using Codex and Claude Code in simulated examples, we looked at how agents call tools, how a GitHub task preserves decisions across sessions, and why a test result belongs to the exact commit it ran on.

The security discussion centred on three questions. What can the agent see? What can it do? What can the team reconstruct afterwards? We turned a customer email into a task while keeping personal details with the support team. We used published cases from OpenAI and Anthropic to discuss the gap between intended and effective access, and connected the example to risk management under ISO/IEC 27001:2022 and AI literacy under the EU AI Act.

I closed with two examples from our work at Promoservice Parma. In the first, a second model identifies a missing test after a human code review. In the second, a company wiki connects meeting notes, procedures and test results, so readers can trace an answer back to the source that supports it.

{% include resource-link.html href="https://www.unipr.it/node/113142" label="Official seminar announcement" meta="University of Parma · Italian" external=true %}

{% include resource-link.html href="/assets/presentations/ai-agent-safety-unipr/index.html" label="Open the interactive presentation" meta="25 slides · Italian" new_tab=true %}
