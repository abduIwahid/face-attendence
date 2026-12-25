# Session 2026-12-25-01 — README/AGENT refresh

Documentation-only pass (daily GitHub upkeep). README.md and AGENT.md still described
the Phase 0 scaffold: "Phase 0 placeholder" demo line pointing at the older Vercel
URL, "Screenshots: TBD", license "TBD" though the MIT LICENSE landed in Phase 0, and
an `npm run seed` command that does not exist in package.json.

Changes:
- README: live demo → https://face-attendance-ai.vercel.app/ (matches repo homepage,
  HTTP 200 verified 2026-12-25), status badge → phases 0–3 complete, seed row and
  screenshots-TBD line removed, license → MIT with LICENSE link.
- AGENT.md: current-phase line → Phases 0–3 closed, Phase 4 next; commands heading
  de-Phase-0'd; seed row removed.
- Changelog + current-state updated per brain/WORKFLOW.md.

No app code, dependencies, or deployment changed. Phase 4 (demo-seed + threshold
tuning, needs real faces) remains the next build step.
