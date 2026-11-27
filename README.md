# NILOY AI HQ

Personal AI-powered digital company, built with Muse.

## What this is

NILOY AI HQ is the operating system for one person's work: software development,
automation, research and Master's applications abroad. It runs on Muse with
subagents, skills, scheduled background work and persistent memory.

## Departments

- Executive — CEO Agent, Project Manager Agent
- Software Development — Senior Full-Stack, Frontend, Backend
- Mobile Development — Android
- Automation — AI Automation Engineer
- Research — Research Specialist
- Design — UI/UX Designer
- Quality Assurance — QA Engineer
- Infrastructure — DevOps Engineer
- Personal Operations — Executive Assistant

## Projects

- **MasterPath AI** — Full-stack scholarship orchestrator for Master's
  applications in Europe and Canada. React + Vite + TypeScript + Tailwind,
  Node.js + Express, 5-agent pipeline (Scholarship Hunter, Edu AI Auditor,
  Humanizer Writing Studio, Focus Energy), Desktop + Android dual-view.
  The code lives in a separate project folder and is published separately,
  because it contains locked personal applicant data.
- **Personal AI HQ dashboard** — command center for projects, tasks, agents,
  automations, documents, email and Master's tracking.

## Reusable skills

Ten custom skills live in the workspace under `custom-skills/`, covering
full-stack development, GitHub management, deployment, AI automation,
university and scholarship research, document processing, UI/UX design,
Android development and quality assurance.

## Rules

- Never invent admission requirements or deadlines. Use official university
  and government sources, with source URLs and verification dates.
- Ask for approval before sending emails, submitting applications, making
  purchases, starting paid services, publishing sensitive data, deleting
  important files or modifying production systems.
- Never commit secrets, tokens, passwords or private keys.

## Tech

- Node.js 24, Python 3.12, Git, GitHub CLI
- Deployments through the Vercel connector (the `vercel` binary in this
  environment is an MCP server wrapper, not a deploy CLI)
