# LEADR

Lead management and outreach orchestration system combining CRM-style lead handling, browser automation, messaging workflows, and LLM-assisted routing.

> Source code is private. This repo is a public technical showcase for hiring/portfolio review.

## What I Built

- Lead-management backend with Express/MongoDB-style APIs, file upload support, email integrations, Stripe hooks, Google APIs, and scraping/automation helpers.
- Outreach controller using a Chrome extension plus Python background process for coordinating browser sessions and message workflows.
- Native messaging bridge between extension and Python runtime.
- Flask dashboard and SQLite state for monitoring outreach sessions, queues, responses, and runtime status.
- LLM response classification/routing through LiteLLM-style provider abstraction.
- Telegram bot integration for alerts, operator control, and quick status checks.

## Technical Scope

- **Backend:** Node.js, Express, MongoDB, Puppeteer, Google APIs, Nodemailer, Stripe
- **Automation:** Python, Playwright/Chrome CDP, Chrome Manifest V3 extension, native messaging
- **State/UI:** SQLite, Flask dashboard, structured queues/logs
- **AI:** LiteLLM provider routing, response classification, message workflow logic
- **Integrations:** Telegram bot, email, lead APIs

## Engineering Notes

- Designed as an operations system: lead intake, queue state, dashboarding, messaging, and response handling are separate concerns.
- Uses LLM routing where judgment is useful, while keeping deterministic state and queue management outside the model.
- Built a browser-extension bridge so web workflows can be controlled without turning the whole system into a fragile script.

