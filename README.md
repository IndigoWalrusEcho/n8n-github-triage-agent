# 🤖 Automated GitHub Issue Triage Agent (n8n + OpenAI)

An event-driven AI workflow built with **n8n** and **OpenAI (`gpt-4o-mini`)** that automatically classifies incoming GitHub issues, assigns the appropriate repository label, estimates priority, and posts a helpful German triage response within ~3 seconds.

> **Live Demo:** Check out [**Issue #8**](https://github.com/IndigoWalrusEcho/n8n-github-triage-agent/issues/8) in this repository to see the agent automatically label an issue and post its triage comment in real time.

---

## 📸 Workflow Overview

![n8n GitHub Issue Triage Workflow](docs/workflow.png)

---

## ⚙️ How It Works (Architecture)

The workflow processes GitHub webhook events through six deterministic and AI-powered stages:

1. **GitHub Trigger (`issues` event):** Listens for real-time issue activity on the repository via GitHub OAuth2 webhooks.
2. **Loop & Event Filter (`If` node):** Evaluates `$json.body.action === "opened"` **AND** `$json.body.issue.labels` is empty. This prevents infinite webhook loops when the workflow itself applies a label and avoids overwriting manually triaged issues.
3. **AI Classification (`Basic LLM Chain` + `gpt-4o-mini`):** Analyzes the issue title and body using OpenAI's structured `json_object` response format. Enforces a strict schema returning:
   - `label`: `"bug"`, `"enhancement"`, `"documentation"`, or `"needs-more-info"`
   - `priority`: `"high"`, `"medium"`, or `"low"`
   - `comment`: A concise, friendly response in German (max. 3 sentences, following modern lowercase informal pronouns *"du/dir/dein"*).
4. **Structured Parsing (`Edit Fields`):** Safely parses the raw LLM string via `JSON.parse($json.text)` into clean, typed string fields (`label`, `priority`, `comment`).
5. **Auto-Labeling (`Edit an issue`):** Updates the GitHub issue via the GitHub REST API with the predicted label.
6. **Automated Response (`Create a comment on an issue`):** Posts a formatted triage summary containing the assessed priority level and AI feedback directly under the issue.

---

## 🧠 Key Engineering Decisions

* **Infinite-Loop Prevention:** Adding a label via the GitHub API triggers a secondary `issues` webhook (`action: "labeled"`). Filtering strictly for `action === "opened"` with an empty `labels` array guarantees single-execution idempotency per new issue.
* **Deterministic LLM Outputs:** Combining `response_format: { type: "json_object" }` in `gpt-4o-mini` with explicit JSON schema instructions eliminates markdown wrapper hallucinations and ensures `JSON.parse()` succeeds reliably downstream.
* **Low Latency & Cost Efficiency:** Using `gpt-4o-mini` keeps end-to-end execution times around **~3 seconds** and token usage near **~215 tokens** per issue.

---

## 🚀 Setup & Reproduction

To run this workflow in your own **n8n** instance (Cloud or Self-Hosted):

1. **Import the Workflow:**
   - Download [`workflow.json`](workflow.json) from this repository.
   - In n8n, open a new workflow, click **`...` → Import JSON**, and select `workflow.json`.
2. **Configure Credentials:**
   - **GitHub OAuth2 API:** Connect your GitHub account in the `Github Trigger`, `Edit an issue`, and `Create a comment on an issue` nodes and select your target owner/repository.
   - **OpenAI API:** Connect your OpenAI API key (or n8n AI Gateway credits) in the `OpenAI Chat Model` node.
3. **Prepare Repository Labels:**
   - Ensure the following four lowercase labels exist under **Issues → Labels** in your GitHub repository:
     - `bug`
     - `enhancement`
     - `documentation`
     - `needs-more-info`
4. **Publish & Test:**
   - Click **Publish** in the top-right corner of n8n and open a new unlabeled issue in your repository to trigger the agent.

---

## 🗺️ Roadmap (v1.1.0)

- [ ] **Priority Escalation Routing:** Add an `If` branch for `priority === "high"` to send instant Slack or email alerts to maintainers.
- [ ] **Fallback Error Workflow:** Add an n8n error trigger to log malformed LLM responses or GitHub API rate limits.
- [ ] **Pull Request Triage:** Extend trigger logic to summarize and label incoming pull requests.
