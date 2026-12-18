---
title: "Why I Built sajjadcommit: My Jekyll Chirpy & VS Code Blogging Workflow"
date: 2026-12-17 22:30:00 -0500
categories: [Meta, Blogging]
tags: [jekyll, chirpy, vscode, github-pages, workflow, documentation]
mermaid: true
---

Human memory is volatile; Git is permanent. 

When you spend hours troubleshooting an F5 BIG-IP DNS listener, debugging an iRule, or structuring an Ansible playbook against iControl REST, the solution feels crystal clear in the moment. Six months later, facing the same edge case, it is far too easy to find yourself reinventing the wheel.

I built **sajjadcommit** (`sajjadcommit.is-a.dev`) to solve that problem—serving as a version-controlled personal runbook and a public log of my progression across **F5 BIG-IP (DNS, LTM, Automation)**, **F5 Certified Administrator (F5-CA) exams**, and future **cloud and AI security** architectures.

> **Why the Bee Emblem?** Like a worker bee orienting toward the sun to gather selective nectar and store it in a structured hive, this site is about disciplined, daily effort—filtering noise into clean, reusable engineering knowledge.
{: .prompt-info }

---

## 1. Architecture & Publishing Pipeline

Rather than maintaining a heavy CMS or database, this blog runs on **Jekyll** with the **Chirpy** theme, hosted on **GitHub Pages** behind my `sajjadcommit.is-a.dev` domain. Every time I push a Markdown file to GitHub, **GitHub Actions** automatically builds and deploys the static site in under 90 seconds.

```mermaid
flowchart LR
    VSCode[VS Code + Markdown] -->|git commit & push| GitHub[GitHub Repo: sajjadcommit.github.io]
    GitHub -->|Triggers| Actions[GitHub Actions Jekyll Build]
    Actions -->|Deploys Static HTML| Live[https://is-a.dev]
```

---

## 2. My VS Code Extension Stack

To keep writing frictionless—especially when mixing prose, YAML playbooks, TCL iRules, and lab diagrams—I standardized on a lightweight set of VS Code extensions:

| Extension | Purpose in My Workflow |
| :--- | :--- |
| **Front Matter CMS** | Provides an in-editor dashboard to scaffold new posts, manage categories/tags, and enforce valid YAML headers. |
| **Markdown All in One** | Speeds up formatting with keyboard shortcuts, clean Markdown tables, and auto-generated Tables of Contents. |
| **Paste Image** | Captures BIG-IP GUI screenshots or `tmsh` terminal outputs directly from the clipboard (`Ctrl+Alt+V`) into `assets/img/`. |
| **Code Spell Checker** | Catches typos across both technical prose and code comments before pushing live. |
| **YAML** | Prevents indentation or syntax errors in Chirpy front matter and Ansible playbooks. |
| **TCL Language Support** | Adds syntax highlighting for F5 BIG-IP iRules (`when DNS_REQUEST`, `when HTTP_REQUEST`). |
| **GitLens** | Streamlines staging, commit history review, and syncing changes directly from VS Code. |

---

## 3. Site Configuration & Privacy Choices

To balance building a visible engineering portfolio while keeping personal details private:

* **Pseudonymous Branding:** Everything is unified under the handle `sajjadcommit` rather than a full legal name.
* **Zero Email Exposure:** Personal email links are omitted from `_data/contact.yml` to prevent scraper spam; readers can follow updates via GitHub or the built-in RSS feed (`/feed.xml`).
* **Scalable Taxonomy:** Categories are kept broad (`[F5 BIG-IP, DNS]`, `[Automation, Ansible]`, `[Certifications, F5-CA]`), while granular keywords (`tmsh`, `wide-ip`, `icontrol-rest`) live in tags.

---

## 4. Repeatable 4-Step Lab-to-Blog Workflow

Whenever I finish a hands-on lab or exam study module, I follow this exact loop:

1. **Create the Post:** Add a new file under `_posts/` following Chirpy's naming convention:
   ```text
   _posts/YYYY-MM-DD-post-title.md
   ```
2. **Populate Front Matter:** Define the title, `America/New_York` timestamp (`-0500`), up to two categories, and lowercase tags.
3. **Document Commands & Diagrams:** Capture `tmsh` outputs, Ansible tasks, Mermaid topology flows, and `.prompt-tip` / `.prompt-warning` callouts for lab gotchas.
4. **Commit & Sync:** Push from VS Code Source Control and verify the live render on `sajjadcommit.is-a.dev`.

---

## What's Next

With the publishing pipeline locked in, upcoming posts will cover:
* **BIG-IP DNS (GTM) Lab Notes:** Transparent caching, DNS Express, Wide IPs, and forwarding listeners.
* **Automating BIG-IP with Ansible:** Practical iControl REST payloads, JSON handling, and idempotent playbooks.
* **F5-CA Certification Path:** Study guides and architectural takeaways for Exams 2 through 5.
