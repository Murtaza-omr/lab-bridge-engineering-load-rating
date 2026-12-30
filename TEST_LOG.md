# LAB 64 — Test Log / سجل الاختبار

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS
Date: 2026-12-30 · Method: 20 tester subagents (parallel, different angles, each scanning every section) → fixes → 4 fresh recheck agents → fixes → final self-check (node --check + DOM-stub smoke).

## 20-agent test — angles
Calculations M1 / M2 / M3+M4 / M5–M8 (hand-verified defaults), CSV strictness, Sabouna assistant, bilingual completeness, edge cases (~380 mutations), animation/design, mobile/perf, docs/footer, honesty/labelling, dashboard/charts, accessibility, code quality/security (incl. ReDoS probe), structural plausibility, usage/first-run, cross-module consistency, visual critique, independent regression (93 asserts).

## Bugs found and fixed (real, with specifics)
1. **All section error messages invisible** (`.err{display:none}`, JS never added `.show`) — err1–err9 now toggle `err show`, incl. CSV line-number rejections.
2. **Sabouna chat bubbles unstyled** (JS class `sab-msg` vs CSS `.msg`) — fixed class; Escape-to-close + focus return added.
3. **Unbounded axle spacing/load froze the tab** (spacing 1e6 → ~80M placements/keystroke) — caps: ≤12 axles, load ≤2000 kN, spacing ≤50 m, train ≤200 m, list ≤200 chars; worst valid render 171 ms in Node.
4. **Quadratic-backtracking numeric regex** (ReDoS, 20k digits ≈2.2 s) — non-ambiguous pattern + 32-char token cap in axle/spectrum/CSV parsing.
5. **Overflow accepted silently** (axle 1e308 → Infinity KPI; spectrum 1e999/1e200; CSV 1e308 → NaN regression shown as success) — finite/magnitude caps everywhere (Sr≤1000, n≤1e9, CSV |v|≤1e9, finite regression check).
6. **Girder rect-section τ 32× wrong** (always divided by web thickness) — τ now uses width at neutral axis; rect defaults τ=1.77 MPa.
7. **Composite σ_top fictitious + sign-inconsistent** (+44.9 transformed vs chart −44.9) — now concrete fibre −6.74 MPa (tension +), steel top-flange −18.38 MPa shown separately, utilisation steel-fibres only (null → — for tee/rect).
8. **Slab crack spacing violated its own limit unflagged** (475 > 322 mm) — crack-governed steel (624 mm²/m), negative-moment steel (316), minimum steel (396), governing flag, KPI5 = governing As; punching φ corrected to 0.75 labelled; negative sMax clamped; negative-Mu over-capacity now errors visibly.
9. **Prestress stage inconsistency** — transfer stresses now use Pi=P0(1−ΔES/fpi)=4027 kN; f_cgp default reconciled 11→8.25 MPa; wDead reconciled to Md (8 kN/m); e<h/2 validated; 0.85 creep factor + straight-tendon/section-1 span documented.
10. **Reaction influence line claimed but not implemented** — implemented ηR=(L−a)/L, max left reaction 294.2 kN at defaults (README/index/MODEL_NOTES now match code).
11. **CONTRIBUTING.md electrical leftover** ("grid-design, protection-settings…") — replaced with bridge wording.
12. **Dashboard/export honesty gaps** — simplified qualifiers on KPI labels both languages, EN kpi8 "simplified" restored, export disclaimer (JSON + CSV comment + BOM), synthetic CSV source flag persisted (status/KPI/export), KPI11 "awaiting CSV" label that clears after analysis.
13. **Sabouna routing/history** — Arabic chip4 «أستخدم» now local; prestress-vs-girder keyword collisions fixed (incl. combined phrases); greeting `hi` word-boundary (which/this no longer hijacked); local live-data answers no longer enter server history; server error text replaced by honest bilingual failure; 15 s fetch timeout; chat DOM capped.
14. **Hero/chart rendering** — single-rAF guard (duplicate loops on tab hide/show), canvas resize rounding (per-frame realloc at DPR 1.5), chart canvas guards, S–N autoscale + decade ticks (Sr=5/300 points were off-canvas), tabular numerals, KPI pulse desync, card shadow/hover, footer panel, how-to icon/nav link.
15. **Cross-module/UX** — module-1 error no longer blanks modules 2/4 unexplained (independent span read); section-type switch sets sensible per-type defaults + disables irrelevant inputs (unused inputs no longer validated); fatigue manual A/m edit switches category to custom; CSV status/aria-labels/title re-translate on language toggle; how-to step 5 includes "press Analyse CSV"; posting state keyed to operating RF; scour ys capped at 2.4a (labelled); dead wrong `udlV` removed; envelope L/60 sampling disclosed.

## Recheck (4 fresh agents)
- Error visibility / Sabouna / caps: PASS (one combined-phrase routing partial → fixed after recheck).
- Calculations: PASS (rect τ expectation in brief was for old 450 mm default; correct 1.77 MPa at new 600 mm default; KPI5→governing As and Sabouna "—%" fixed after recheck).
- Animation/charts/i18n/UX: mostly PASS; partials fixed after recheck (chart canvas guard, CSV synthetic flag in CSV export, sabPanel aria-label, KPI11 dynamic label, disabled-but-validated fy).
- Full regression: PASS 78/78 harness checks; 2 minor items fixed after recheck (negative-Mu silent null, disclaimer path wording).

## Final self-check (builder)
- `node --check` on extracted script: OK.
- DOM-stub smoke with HTML defaults: 14 KPIs computed, no NaN/Infinity; defaults — envelope 2,055.7 kN·m @14.5 m, shear 131.7 kN, utilisation 35.9%, L/538, As,gov 624 mm²/m, prestress service bottom −1.68 MPa, ΔL 25.20 mm, RF 1.319, fatigue D 0.016935/yr, scour margin 3.35 m, R² — (awaiting CSV; sample 0.99991), influence peak 7.500 m, bearing γ 0.382, camber 22.9 mm.
- Video: make_cartoon.py → 37.9 s voiced MP4 (ffprobe 37.92 s).

## Not tested
- Real iPhone / real browser rendering and touch (no live browser in this run) — needs Mortada's phone verdict after publishing.
- Live Sabouna endpoint general-question reply (mocked/stubbed in tests; endpoint behaviour verified by code + failure path).
- GitHub/X/YouTube publishing and platform integration (parent handles; not done here).
