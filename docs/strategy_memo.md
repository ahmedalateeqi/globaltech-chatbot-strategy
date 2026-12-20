# STRATEGY MEMO: GlobalTech Retail Multi-Lingual Chatbot Upgrade

**To:** GlobalTech Retail Leadership Team  
**From:** Ahmed Alateeqi, Junior AI Consultant, NexusGen AI  
**CC:** Marcus Chen, Senior AI Solutions Architect  
**Date:** December 21, 2026  
**Subject:** Transition Strategy for Generative AI Customer Support  

---

## Executive Summary

GlobalTech Retail's legacy rule-based support system protects predictability on narrow workflows, but it struggles with multi-lingual nuance, edge-case phrasing, and ongoing maintenance costs. NexusGen AI recommends a controlled transition to a Gemini-powered generative architecture governed by negative prompting, deterministic translation checks (BLEU), and human-in-the-loop (HITL) / A-B evaluation so leadership can modernize support while protecting brand safety.

## Section 1: Architecture — Generative vs. Discriminative Models

**Discriminative (rule-based / classification) models** learn boundaries to map inputs to fixed labels, intents, or pre-authored responses. They perform well on closed-set routing (e.g., ticket tagging), but cannot synthesize fluent, context-aware answers outside scripted trees.

**Generative models** estimate the probability distribution of language, enabling multi-turn context retention, natural phrasing across dialects, and adaptive customer support responses.

**Why a generative approach is required for GlobalTech Retail:**
- **Multi-lingual scale:** Maintaining static decision trees and canned translations across every regional market does not scale sustainably.
- **Unstructured customer queries:** Shoppers combine product identifiers (such as the *SmartHome Hub*), symptoms, and policy questions that rigid classifiers frequently misroute.
- **Faster governance updates:** Policy and product changes can be managed centrally through controlled prompts, retrieval layers, and escalation rules rather than rewriting brittle rule graphs per locale.

## Section 2: Prompting Strategy — Negative Prompting & Risk Mitigation

Leadership's concern over brand safety, toxic outputs, hallucinations, and unauthorized commitments is well-founded. **Negative Prompting** reinforces safety boundaries inside the system instruction by explicitly defining prohibited behaviors alongside required escalation paths.

**Core guardrails in our prototype:**
- **Tone & conduct:** Block slang, profanity, insults, sarcasm, and hostility mirroring.
- **Legal & policy boundaries:** Block legal advice, liability admissions, lawsuit guidance, and fabricated warranty/refund terms.
- **Controlled escalation:** Acknowledge frustration neutrally, state scope limits clearly, and route disputes to authorized GlobalTech Retail specialists.

*Defense-in-depth note:* Prompt constraints reduce risk, but production systems should combine them with grounded retrieval (RAG), output validation, and deterministic human handoffs.

## Section 3: Evaluation Plan — BLEU Score vs. Human-in-the-Loop (HITL)

### Translation Evaluation: BLEU Score
- **Use case:** Automated regression testing of localized help-center strings, macros, and static templates against reference translations.
- **Pipeline:** Score candidate outputs against `data/sample_translations.csv` using corpus/sentence BLEU plus protected-term checks (`GlobalTech Retail`, `SmartHome Hub`). *Note: the attached `sample_translations.csv` contained no rows at intake, so baseline scoring starts once reference pairs are populated.*

### Open-Ended Chat: Why BLEU Is Unsuitable & HITL / A-B Testing
- **Why BLEU fails for chat:** Conversational support admits many valid paraphrases. BLEU cannot verify factual grounding, policy compliance, tone de-escalation, or safe refusal of legal questions.
- **Recommended approach:**
  1. **Human-in-the-Loop (HITL) review:** Rubric-based QA sign-off on safety, accuracy, and empathy, with mandatory human escalation on legal threats, billing disputes, or hardware safety incidents.
  2. **A-B testing:** Compare the baseline workflow against the Gemini candidate on controlled traffic slices using containment rate, CSAT, escalation rate, handle time, and policy-incident rates prior to full cutover.
