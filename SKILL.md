---
name: vigil-dashboard
description: Build or extend Vigil, a personal account (PA) dealing compliance dashboard for banks. It lists monitored employees, flags restricted or unapproved employee trades from broker API feeds and uploaded PDF statements, automates quarterly statement reminders, and keeps breach decisions with a human compliance reviewer. Use when asked to create, modify or restyle the Vigil dashboard, its compliance rules, its reminder emails or its backend connection.
---

# Vigil dashboard

Vigil is a compliance dashboard. It monitors employees' personal trades, flags breaches of the PA dealing policy, and chases missing statements. Tagline: "Personal trading, under watch."

## Stack and layout
- React 18, TypeScript, Vite and Tailwind CSS. No component library: small primitives live in `src/components/ui.tsx` (`Card`, `CardHeader`, `Pill`, `Avatar`, `Button`, `Modal`, `Logo`).
- Backend: FastAPI and Pydantic. **The backend is the source of truth** for models, status values, policy constants and routes. Frontend types mirror `backend/app/models.py`, and the JSON is camelCase.
- In dev, Vite proxies `/api` to `http://localhost:8000` (`server.proxy`). `VITE_API_URL` is only for a different backend host. Allow tunnel hosts under `preview.allowedHosts` when sharing a public link.

```
src/
  App.tsx                 page routing (state, no router), data loading, quarter selector, header status
  types.ts                mirrors backend models
  lib/config.ts           policy constants (copy from backend config.py)
  lib/compliance.ts       local fallback trade checker (mirrors backend checker)
  lib/quarters.ts         quarter maths and due dates
  lib/reminders.ts        statement-request schedule, email text, escalation
  lib/api.ts              backend calls; every call fails soft (returns null or {})
  lib/dataset.ts, csv.ts  load CSVs and statement PDFs from the dataset folder
  components/             Sidebar, EmployeesTable, EmployeeDrawer, FlaggedTrades,
                          ForbiddenTimeline, ActionPanel, EmailsView, ManualFollowUps,
                          NewEmployeeModal, EmailComposer
```

## Pages (sidebar)
Overview, Forbidden Trades, Employees, Sign-ups, Red Flags and Emails. Show badge counts for open items.

- **Overview:**
  - 4 KPI cards: employees monitored, sign-up completion, statements received this quarter, flags awaiting review.
  - Main column: Employees table, then the Forbidden Trades timeline.
  - 320px right column: action cards (New employee, Follow up on sign-ups, Statement reminders), then Flagged Trades. Flagged Trades stretches to the bottom and scrolls.
- **Employees table:**
  - Tabs: All, Flagged, No accounts declared, Statement issues.
  - Department filter, a sort menu (Employee ID, Name A–Z, Name Z–A, Most flags) and search.
  - Columns: name with department, role, signed up, trading platforms (API/statement chips), APIs connected, quarter statement status, flags.
  - Flagged rows are tinted red. Clicking a row opens the employee drawer (accounts, trades, statement PDFs).
- **Employees page:** starts with the "Ignored follow-ups — manual email needed" section (see `references/reminders.md`).
- **Flagged trade card:** shows employee, date, ticker, side, quantity, net amount, breach pills with their detail text, and the source (API name or statement).
  - Actions: **Clear — not a breach** and **Investigate**. Investigate only records outcome `breach` and shows "no email sent".
  - Both can be undone.
  - **Never auto-draft or send an email about a trade.** Compliance must review manually first.
- **Forbidden Trades timeline:** one row per restricted security. The restricted window is a hatched red bar, the selected quarter is shaded, and red dots mark breaching trades.
- **Emails:** shows the automation rules, the sent log, the upcoming schedule and a detail view of each email with its recipients.
- **Quarter selector** (top right): filters every view by quarter. Mark quarters without data as "No data" and the current quarter as "current".
- **Header status:** "Live backend API", "Backend connected (statements) · trades checked locally…" or "Local fallback".

## Data
- Dataset folder: `pa_dealing_dataset/Data - USE THIS/`. It contains `employees.csv`, `employee_accounts.csv`, `broker_api_trades_*.csv`, `preclearance_requests.csv`, `restricted_list.csv`, `securities.csv` and `statements/*.pdf`.
- **Never read `answer_key/` from application code**; it is for tests only.
- Prefer backend endpoints (`/api/trades`, `/api/statements/status`, `/api/statements/upload-links`, `/api/statements/files/{name}`). If one is unavailable, fall back to the local CSVs and the local checker.
- Poll statement status every 15s so new uploads appear.

## References
- `references/data-model.md`: types and enums.
- `references/compliance-rules.md`: the trade checker algorithm and breach codes.
- `references/reminders.md`: statement reminder schedule, email text, escalation and upload links.
- `references/design.md`: the Aurora visual style (colours, fonts, components).

## Rules of thumb
- Keep changes focused. Mirror backend names exactly and don't invent new status values.
- All results must be explainable: every breach carries a human-readable `detail` string.
- Human in the loop: nothing about a possible breach reaches the employee automatically.
- Check the build with `npm run build` and `npx eslint .`. If the backend changed, run `pytest` in `backend/`.
