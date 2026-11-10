# Maximizing and Saving GitHub Copilot AI Credits

A practical guide to getting the most out of GitHub Copilot while spending as few **GitHub AI Credits** as possible — covering what's free/unlimited, model choice, agents, customization, and context management.

> Related: [[Setting Up GitHub Copilot]] | [[GitHub Copilot Features and Models]] | [[Best Practices for Writing Copilot Prompts]]

---

## 1. How Copilot billing works

GitHub is **usage-based billing**:

- Every interaction consumes **tokens**: input (what's sent), output (what's generated) and cached (context reused from earlier turns).
- Each model has its own **per-token price**. The total is converted into **AI credits** — **1 AI credit = $0.01 USD**.
- Cost = **model price × tokens used**. Bigger models, longer conversations and agentic loops cost more.
- Included credits **reset at 00:00 UTC on the 1st of each month** and **do not roll over**.

### Monthly allowances
The current plan is **Copilot Business**

| Plan | Price | Included AI credits |
| --- | --- | --- |
| Copilot Free | $0 | Small allowance, auto model selection only, 2,000 completions/month |
| Copilot Student | $0 | Small allowance, auto model selection only, **unlimited** completions |
| Copilot Pro | $10/month | 1,500 (1,000 base + 500 flex) |
| Copilot Pro+ | $39/month | 7,000 (3,900 base + 3,100 flex) |
| Copilot Max | $100/month | 20,000 (10,000 base + 10,000 flex) |
| Copilot Business | $19/user/month | $19 of credits per user, **pooled across the organisation** |
| Copilot Enterprise | $39/user/month | $39 of credits per user, **pooled across the enterprise** |

> For **Business / Enterprise** seats, credits are pooled across the organisation and admins control budgets. If you run out, GitHub.com shows a banner letting you **request more budget from your administrator**.

---

## 2. What's free / unlimited (use these freely)

| Feature | Cost |
| --- | --- |
| **Code completions** (inline ghost text) | ✅ **Unlimited** on all paid plans (Business, Enterprise, Pro, Pro+, Max) and Student. Free plan: 2,000/month. **No AI credits.** |
| **Next Edit Suggestions (NES)** | ✅ **Unlimited** on paid plans. **No AI credits.** |
| Custom instructions, prompt files, agents & skills files | ✅ Free to create — they're just files. (They add to input tokens when *used*, see §6.) |
| Usage dashboard / budgets | ✅ Free |

**Things that _do_ consume AI credits:** Copilot Chat (ask/edit/agent/plan), Copilot CLI, Copilot cloud agent, Copilot Spaces, Spark, third-party coding agents, and **Copilot code review** (which *also* consumes **GitHub Actions minutes**).

> 💡 **Biggest saving tip:** For small, local edits, just **start typing and let completions / NES do the work** instead of opening chat. It costs nothing.

---

## 3. Choose the right model

Model choice is the fastest lever on cost. Defaulting to the most powerful model for everything burns credits and can even reduce quality (the model "overthinks" simple tasks).

| Task type | Model category | Examples of tasks |
| --- | --- | --- |
| Routine, well-scoped | **Lightweight** | Renames, formatting, docs, small refactors, writing tests from a clear pattern, simple questions |
| Clear plan, needs execution | **Versatile / mid-tier** | Implementing a feature from an agreed plan, multi-file edits |
| Hard thinking | **Powerful / reasoning** | Architecture, tricky debugging, system design, writing the plan |

Additional tips:

- **Use Auto model selection** — paid plans get a **10% discount** on model costs in Copilot Chat and cloud agent.
- **Try Copilot Fusion** — automatically picks the most efficient model (or combination) for each task, with *Standard / High / Max* effort levels. Start with **Fusion Standard**.
  - 🎁 Promo: **30% discount** on model costs with Copilot Fusion on paid plans **until 30 Nov 2026**.
- **Keep reasoning effort at the default.** Raise it only for genuinely hard problems — higher reasoning = more output tokens.
- **Avoid "long context" tiers unless needed.** Many models charge roughly **2× per token** once input exceeds their context threshold (e.g. >200K/272K tokens).
- **Plan with a strong model, implement with a cheaper one** (see §5).

---

## 4. Preserve the cache (cheap tokens)

Cached input tokens are billed at roughly **10% of normal input price**. In agent sessions the same large context (system prompt, files, tool definitions) is re-sent every turn, so caching matters a lot.

These actions **invalidate the cache** and make the next request re-bill the full context:

- ❌ **Switching models mid-session** — pick one model (or Auto/Fusion) and stick to it.
- ❌ **Changing reasoning level, context size, or enabled tools mid-session** — set these *before* you start.
- ❌ **Resuming an old session** — caches expire after inactivity (~1 hour for most models, ~24 hours for OpenAI). Start a fresh session or `/compact` first.

---

## 5. Using agents efficiently

Agent mode, Copilot CLI and cloud agent make **many model calls per task** — they are the biggest consumers of credits.

### Research → Plan → Implement

Don't do everything in one long session. Split it:

1. **Research** – let the agent find the relevant files and dependencies.
2. **Plan** – create a structured plan with a **reasoning model**.
   - VS Code: choose **Plan** from the agent dropdown.
   - Copilot CLI: `/plan`.
3. **Implement** – start a **new session**, give it the plan, and use a **cheaper/mid-tier model**.

### Subagents

- Run **subagents on cheaper models**. They have their own isolated context, so a lighter model is usually enough, and it doesn't break the main session's cache.
- Only delegate work that genuinely needs separate context — every subagent re-reads files and costs tokens.

### Set session limits (CLI / SDK)

- In **Copilot CLI** and **Copilot SDK** you can set an **AI credit session limit** before a task. When reached, the agent stops cleanly and asks whether to continue.
- Great for capping long autonomous tasks and finding the minimum budget that still gives good results.

### Choose the lightest mode that works

| Need | Use |
| --- | --- |
| Small inline change | Completions / NES (free) |
| Quick question / explanation | **Ask** mode with a lightweight model |
| Targeted edit in known files | **Edit** mode or inline chat with the files attached |
| Multi-step / multi-file work | **Agent** mode |
| Background task producing a PR | **Cloud agent** — be specific, it runs autonomously |

### Add deterministic guardrails

Agents that can **run tests, linters and builds** catch mistakes early instead of compounding them over many expensive turns. Make sure your repo's build/test/lint commands are documented (ideally in `copilot-instructions.md`).

---

## 6. Copilot customization (instructions, prompts, agents, skills)

Good customization **reduces** credit usage because the agent explores less and retries less. Bad (bloated) customization **increases** it, because it's sent on every request.

| File | Purpose | Cost tip |
| --- | --- | --- |
| `.github/copilot-instructions.md` / `AGENTS.md` | Repo-wide guidance, project map, build/test commands | Keep **short and specific** — included in every request |
| `.github/instructions/*.instructions.md` | Scoped rules via `applyTo` globs | Prefer these over one giant file, so rules only load for matching files |
| `.github/prompts/*.prompt.md` | Reusable prompts (slash commands) | Encode good, well-scoped prompts once; reuse forever |
| `.github/agents/*.agent.md` | Custom agents with own tools/model | Restrict **tools** and pin a **cheaper model** for routine agents |
| `SKILL.md` skills | On-demand domain knowledge | Only loaded when relevant — better than stuffing everything in instructions |

**Include:** required frameworks/patterns, known pitfalls the agent repeats, build/test/lint commands, a brief project structure map, output expectations (e.g. "be concise").

**Avoid:** long generic docs, AI-generated boilerplate that doesn't reflect our code, rarely-used details, duplicated content.

> 💡 In Copilot CLI, run `/chronicle cost-tips` (or `/chronicle tips`) to analyse your past sessions, then feed recurring findings back into `copilot-instructions.md`.

---

## 7. Keep context lean

Everything Copilot sees is billed as input tokens: open tabs, attached files, the full conversation history and tool definitions.

- **New topic → new chat.** Long threads carry their whole history into every request. (CLI: `/new` or `/clear`.)
- **Compact long sessions** you want to keep going: `/compact` in CLI (optionally `/compact focus on the auth module`). Check usage with `/context`.
- **Attach only what's needed** — use `#file` / `#selection` for specific files rather than `#codebase` when you already know where the problem is. Close unrelated editor tabs.
- **Limit tools.** Every enabled tool adds its definition to every request. Enable only the tools you need.
- **Don't paste huge logs** — paste the relevant error and a few lines around it.

---

## 8. Write better prompts (fewer retries)

A vague prompt leads to exploration, wrong guesses and retries — all paid. A good prompt has:

1. **A clear task** – what's wrong, where, and the expected result.
2. **Context up front** – the relevant files, errors, logs or inputs.
3. **A stopping condition** – what "done" looks like, so the agent doesn't keep refactoring unrelated code.

```text
❌ fix the login bug

✅ In src/auth/login.ts, users with an expired refresh token get a 500 instead of
   being redirected to /login. Make the handler catch TokenExpiredError and redirect.
   Add a unit test in login.test.ts. Don't change other files.
```

> 📖 See [[Best Practices for Writing Copilot Prompts]] for a full guide.

---

## 9. Monitor and control spending

- **Personal usage:** GitHub → *Settings → Billing and licensing* → usage dashboard.
- **Avoid surprise charges (individual plans):** create a **Bundled AI credits budget** of **$0** and enable **Stop usage when budget limit is reached**.
- **Organisation (Business/Enterprise):** admins can set budgets at enterprise, cost-centre and user levels, and choose to cap or allow additional usage once the pooled allowance is exhausted.
- Remember **Copilot code review** also uses **Actions minutes** — avoid re-requesting reviews repeatedly on unchanged PRs.

---

## Quick checklist ✅

- [ ] Use **completions / NES** (free & unlimited) for small edits.
- [ ] Default to **Auto** or **Fusion Standard**; use powerful models only for hard problems.
- [ ] **Don't switch models** or tools mid-session.
- [ ] **New chat per topic**; `/compact` long CLI sessions.
- [ ] **Plan** with a reasoning model, **implement** with a cheaper one in a fresh session.
- [ ] Run **subagents on cheap models**.
- [ ] Keep `copilot-instructions.md` **short, specific and up to date**.
- [ ] Enable **only the tools you need**.
- [ ] Write prompts with a **clear task, context and stopping condition**.
- [ ] Set **session limits** and **budgets**.

---