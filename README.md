# SAADi agent: dashboard demo

A live demo of the dashboard for my outreach and job-search agent, running on made-up data.

The real agent runs privately on my Mac. It finds leads and jobs on LinkedIn, X, Reddit, Contra and email, and drafts every message with a local model (Gemma). Nothing goes out until I approve it. Every approval and rejection is saved as training data for fine-tuning that model.

What you can try here:
- **Approvals:** approve or reject a card, then undo within 5 seconds. On a phone, swipe; on a keyboard, J/K to move, A to approve, R to reject.
- **Model health:** known-answer tests on the local model, how often its drafts are used, a head-to-head with Claude, and labels towards fine-tuning.
- **Activity:** actions per day by platform.

Built with React and TypeScript (Vite). This repository holds only the built demo; every person, company and message in it is invented.
