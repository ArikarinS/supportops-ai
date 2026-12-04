# SupportOps AI

**Intelligent Support. Faster Resolution. Better Experiences.**

A static, responsive portfolio dashboard demonstrating AI-assisted support operations for a fictional non-custodial cryptocurrency wallet.

## What this demonstrates
- Ticket intelligence using a synthetic ticket register
- Prompt-assisted support workflows
- QA experiment tracking and safety review
- Escalation governance and human-in-the-loop controls
- Operations KPI definitions and measurement discipline

## Important scope and data notes
- All ticket scenarios are synthetic.
- Experiment scores are provisional human assessments of submitted exercises, not model benchmarks or measured production outcomes.
- The dashboard is a static portfolio prototype. It does not connect to a live ticketing system, run AI inference, or perform real escalations.
- Do not add customer personal data, recovery phrases, private keys, passwords, or confidential employer information.

## Run locally
Open `index.html` in a browser. For best results, serve the folder with a local static server because the dashboard loads `data/portfolio-data.json`:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a public repository named `supportops-ai`.
2. Upload the contents of this folder to the repository root.
3. In **Settings → Pages**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)`, then save.
5. GitHub Pages will publish the static portfolio.

## Suggested portfolio description
SupportOps AI is a no-code AI workflow design project focused on safer, faster support operations for non-custodial crypto wallets. It demonstrates ticket triage, response drafting, QA validation, escalation controls and KPI definitions, with human review for consequential actions.

## Project owner positioning
AI Workflow Designer & Support Operations Specialist

This is a portfolio project demonstrating workflow design and QA judgement; it is not a claim of AI engineering or production deployment experience.
