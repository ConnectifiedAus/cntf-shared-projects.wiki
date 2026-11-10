# Best Practices for Writing Copilot Prompts

A practical guide to writing prompts that get the right result **first time** — fewer retries, less back-and-forth, and fewer AI credits spent.

> Related: [[Setting Up GitHub Copilot]] | [[GitHub Copilot Features and Models]] | [[Maximizing GitHub Copilot AI Credits]]

---

## 1. Why prompts matter

Copilot only knows what you tell it plus what it can find. A vague prompt makes the model **guess**, **explore** the codebase, and often **do the wrong thing** — and every one of those steps costs tokens. A clear prompt is the cheapest and fastest way to a good result.

---

## 2. Anatomy of a good prompt

A good prompt usually answers these questions:

| Element | Question it answers | Example |
| --- | --- | --- |
| **Goal** | What should be done? | "Add pagination to the orders API." |
| **Location** | Where in the code? | "`src/api/orders.ts`, the `getOrders` handler." |
| **Context** | What does the model need to know? | "We use cursor-based pagination elsewhere — see `src/api/customers.ts`." |
| **Constraints** | What must / mustn't change? | "Don't change the response shape for existing clients. No new dependencies." |
| **Done criteria** | How do we know it's finished? | "Add tests in `orders.test.ts`; `npm test` must pass." |
| **Output format** | What should the answer look like? | "Just make the change, then give a 2-line summary." |

You don't need all six every time — but the more of them you include, the less the model has to guess.

---

## 3. Core principles

### Be specific
State the exact problem, the expected behaviour, and the actual behaviour.

```text
❌ the report is broken

✅ The monthly sales report in ReportService.GenerateMonthly() shows totals in USD
   instead of AUD. It should use the tenant's currency from TenantSettings.Currency.
```

### Give context up front
Attach or name the relevant files, error messages and inputs instead of making the agent search for them.

- Use `#file`, `#selection` or drag files into chat.
- Paste the **relevant** part of an error / stack trace — not the whole log.
- Point to an existing example to copy: *"Follow the same pattern as `CustomerRepository`."*

### Scope it tightly
One prompt = one task. Break big work into steps.

```text
❌ Refactor the billing module, add logging, fix the tests and update the docs.

✅ Step 1: Extract the tax calculation in BillingService into a TaxCalculator class.
   Keep behaviour identical. Don't touch other files yet.
```

### Define "done"
Give a stopping condition so the agent doesn't keep "improving" unrelated code.

- *"Stop once the build passes and the new test is green."*
- *"Only modify files under `src/payments/`."*
- *"Don't refactor anything that isn't needed for this fix."*

### State constraints and preferences
Framework versions, coding conventions, libraries to use or avoid, performance or security requirements.

```text
Use the existing ILogger<T> — don't add Serilog. Target .NET 8. Keep it async.
```

### Say what you want back
- *"Explain first, don't change any code."* (for questions / investigation)
- *"Give me a plan as a numbered list before implementing."*
- *"Be concise — just the code change and one sentence summary."*

---

## 4. Pick the right mode for the prompt

| You want to… | Use | Prompt style |
| --- | --- | --- |
| Understand code / ask a question | **Ask** | Question + the relevant file/selection |
| Make a targeted change in known files | **Edit** / inline chat | Exact change + files attached |
| Design an approach | **Plan** | Goal, constraints, open questions — ask for a plan only |
| Implement multi-step work | **Agent** | Goal + plan (or link to it) + done criteria |
| Delegate a task to run in the background | **Cloud agent** (issue / PR) | Write it like a well-formed issue: problem, acceptance criteria, files |

---

## 5. Iterate, don't restart

- If the answer is close, **refine** it: *"Good, but keep the old method as a wrapper for backward compatibility."*
- If the conversation has gone off track, **start a new chat** with a better prompt rather than piling on corrections — long, confused threads cost more and produce worse results.
- When the model makes a wrong assumption, **correct the assumption** explicitly instead of just saying "that's wrong".

---

## 6. Reuse good prompts

If you find yourself writing the same kind of prompt repeatedly, save it:

- **Prompt files** – `.github/prompts/<name>.prompt.md`, invoked as `/name` in chat.
- **Custom instructions** – put standing rules (conventions, build/test commands) in `.github/copilot-instructions.md` or scoped `.github/instructions/*.instructions.md` so you don't repeat them in every prompt.

Example prompt file `.github/prompts/add-unit-tests.prompt.md`:

```markdown
---
description: Add unit tests for the selected code
---
Write unit tests for the selected code.

- Use xUnit and FluentAssertions, following the patterns in the existing test project.
- Cover the happy path, edge cases and error handling.
- Don't modify the code under test.
- Run the tests and make sure they pass.
```

---

## 7. Common mistakes

| Mistake | Better |
| --- | --- |
| "Fix it" / "It doesn't work" | Describe expected vs actual behaviour and include the error |
| Pasting a 2,000-line log | Paste the error and a few surrounding lines |
| Many unrelated tasks in one prompt | One task per prompt, or ask for a plan first |
| No constraints | Say which files/libraries to use or avoid |
| No definition of done | Specify tests, build, or the exact outcome required |
| Continuing a long, derailed chat | Start a new chat with a clearer prompt |
| Repeating the same rules every time | Move them into custom instructions or a prompt file |

---

## 8. Examples

**Bug fix**
```text
In src/auth/login.ts, users with an expired refresh token get a 500 instead of
being redirected to /login. Catch TokenExpiredError in the handler and redirect.
Add a unit test in login.test.ts. Don't change other files.
```

**New feature**
```text
Add a "Export to CSV" button to the Orders page (src/pages/Orders.tsx).
Use the existing exportToCsv() helper in src/utils/export.ts.
Export only the currently filtered rows. Match the styling of the existing "Print" button.
```

**Investigation (no changes)**
```text
Don't change any code. Explain why OrderSyncJob sometimes processes the same order twice.
Look at OrderSyncJob.cs and the queue configuration in appsettings.json.
List likely causes, ranked by probability.
```

**Planning**
```text
I need to migrate our file uploads from local disk to Azure Blob Storage.
Constraints: no downtime, existing URLs must keep working, .NET 8.
Give me a step-by-step plan with risks. Don't implement anything yet.
```

---

## Quick checklist ✅

- [ ] Clear **goal** — what, where, expected result.
- [ ] Relevant **context** attached (files, errors, examples).
- [ ] **Constraints** stated (files, libraries, conventions).
- [ ] **Done criteria** defined (tests, build, outcome).
- [ ] **One task** per prompt; plan first for big work.
- [ ] Right **mode** (Ask / Edit / Plan / Agent).
- [ ] Reusable prompts saved as **prompt files** or **instructions**.

---
