# Projects

Both are my own projects, not client work.

## 1. API Support Triage

**Title:** AI assistant that drafts API support replies in Gmail

**In one line:** Finds the real reason behind an API support email and leaves a checked reply in your drafts.

**Description:**

> API support emails take time: read the message, search the logs, check the docs, write back. This tool does the digging. It connects Gmail, API docs and API logs to Claude, finds the likely cause for that customer, and leaves a reply in Gmail drafts. Code checks each reply for real evidence, invented numbers, risky promises and other customers' data. Legal threats and refunds go to a person. It never sends anything. My own working proof of concept, tested on invented data.

**Skills:** Python, AI agents, Claude, Model Context Protocol (MCP), API integration, Gmail, customer support automation

**Link:** https://github.com/Archik2025/api-support-triage

**Pictures:**

![A customer email next to the drafted reply](images/triage-1-reply-in-drafts.png)
![Results for five support emails](images/triage-2-inbox-summary.png)
![The three things to connect, and the checks](images/triage-3-how-it-works.png)

## 2. agentcheck

**Title:** Free scanner: can AI agents use your API?

**In one line:** Scans an OpenAPI file and shows what confuses AI agents, with a fix for each problem.

**Description:**

> AI agents choose API calls from the text in your API spec. If it is vague, they call the wrong endpoint or send wrong inputs. agentcheck scans an OpenAPI file and lists what will trip agents up, with a fix for each problem. It runs in the browser, so the file is never uploaded. A second stage lets a real agent answer questions with the API and checks every answer. On Stripe's public spec it found 10 things to fix across 612 endpoints. My own project, free and open source.

**Skills:** Python, OpenAPI, REST APIs, AI agents, API documentation, developer tools, testing

**Links:** https://archik2025.github.io/agentcheck/ and https://github.com/Archik2025/agentcheck

**Pictures:**

![The scanner in the browser](images/agentcheck-1-scanner.png)
![The scan result for a large public API](images/agentcheck-2-result.png)
![Problems with how to fix each one](images/agentcheck-3-fixes.png)
