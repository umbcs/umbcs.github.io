---
layout: post
title: Trustworthy AI After Deployment - Robust Unlearning and Privacy in Agent Memory
---

Seminar by Dr. Meng Ding

When: 12:00 PM, Dec 7, 2026 (Mon)

Where: Web Lab (M-3-0732)

AI systems continue to learn and accumulate information after deployment, creating new challenges for privacy and trustworthiness. How can a model keep unwanted knowledge forgotten while continuing to learn? How can an AI agent remember useful information without revealing private facts through connections across past interactions? In this talk, I will present two recent works addressing these questions. First, I will introduce Update-Matched Unlearning (UMU), a method that addresses a central tension in machine unlearning: defenses against relearning can also impair a model's ability to acquire new knowledge. By comparing a model and its reference under the same parameter updates, UMU reduces harmful relearning while preserving subsequent learning ability. Second, I will present MemJoin, a benchmark that evaluates whether agent memory systems combine seemingly harmless clues across interactions to disclose sensitive information. Across six memory systems and seven reader models, we find privacy leakage in every tested combination and show that the connections between stored facts play a critical role in disclosure. Together, these works highlight the importance of evaluating trustworthiness as models undergo further training and agents accumulate memories.

