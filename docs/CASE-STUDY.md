# SupportOps AI — Project Case Study

**Positioning:** AI Workflow Designer & Support Operations Specialist  
**Project type:** No-code / static portfolio prototype  
**Domain:** Non-custodial crypto wallet support  
**Repository:** https://github.com/ArikarinS/supportops-ai  
**Live dashboard:** https://arikarins.github.io/supportops-ai/

## Contact
- **Email:** sameeya.ranjan@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/sameeya-ranjan/

## Executive summary

SupportOps AI is a practical workflow-design project exploring how AI-assisted support operations can improve ticket triage, response drafting, escalation consistency, quality assurance and operational visibility in a non-custodial crypto wallet environment.

The prototype uses synthetic support tickets and keeps a human reviewer responsible for consequential customer-facing guidance, security incidents and escalation decisions.

## Problem framing

Crypto wallet support can involve uncertain transaction states, network-specific behaviour, missing or mismatched assets, application defects and potential security incidents. Automation that overstates certainty or gives unapproved recovery instructions can create additional customer risk.

The project therefore focuses on controlled assistance rather than autonomous resolution.

## What was delivered

- **Ticket Intelligence:** searchable synthetic ticket register with suggested category, priority, sentiment, next step and queue.
- **Prompt Library:** reusable prompt patterns for classification, customer response drafting, engineering escalation, QA review and daily operations summaries.
- **QA & Experiments:** four documented prompt and review exercises.
- **Escalation Manager:** illustrative severity routing and ten proposed safety and operational controls.
- **Operations Analytics:** definitions for eight support and AI-quality metrics, with explicit data-readiness limitations.
- **Recruiter-facing case study:** project rationale, validation findings, relevant experience and scope boundaries.

## Validation and findings

Four exercises received provisional human assessments:

| Exercise | Focus | Assessment |
|---|---|---:|
| Experiment 01 | Pending Ethereum transaction response | 25/30 (83.3%) |
| Experiment 02 | Quality-control review | 27/30 (90%) |
| Experiment 03 | Five-scenario technical troubleshooting | 43/50 (86%) |
| Experiment 04 | Safety and escalation audit | 45/50 (90%) |

These are qualitative human assessments of submitted work, not statistically validated model accuracy or production performance.

The five-scenario audit resulted in one approved scenario, three requiring revision and one rejected. Important findings included:

- Security owns wallet migration guidance; frontline agents should use only a Security-approved script.
- Third-party wallet-connection or approval-checking sites must not be recommended unless explicitly approved.
- Reset or resync guidance must point to an exact, verified wallet help article and must not imply unverified effects.
- Escalation must not be claimed until it is confirmed in the ticketing system.
- Reported unknown transactions must be distinguished from confirmed unauthorised activity.
- Network-specific fee and transaction-ordering claims require current primary sources.

## Relevant professional experience

The project design draws on experience at Exodus across APAC team leadership, Customer Success Engineering (Level 3), Learning & Development, hack investigations and desktop/mobile QA.

Relevant support delivery included handling up to 120 tickets per shift across email, live chat, Slack and customer calls. APAC workflow redesign contributed to a 20% CSAT improvement, a 35% reduction in average resolution time and a 50% backlog reduction over three months.

## Tools and methods

- No-code workflow and prompt design
- Static HTML/CSS/JavaScript dashboard
- Spreadsheet-based ticket register, QA scorecard and prompt library
- Synthetic scenario design and human review
- GitHub and GitHub Pages for versioning and publication

## Limitations and integrity

This is a static portfolio prototype. It does not connect to a live ticketing platform, execute AI inference, create real escalations or measure production outcomes. All ticket scenarios are synthetic. No customer personal data, recovery phrases, private keys, passwords or confidential employer information are included.

## Next development opportunities

1. Add a controlled test harness with a labelled evaluation set and repeatable scoring rubric.
2. Add evidence links and review dates to network-specific knowledge guidance.
3. Add a simulated workflow walkthrough showing human approval and escalation hand-offs.
4. Connect only approved sample data sources if a future live prototype is developed.
