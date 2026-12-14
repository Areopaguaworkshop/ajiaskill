---
template: doc
title: Skill matching implementation progress
---
## Goal
Improve English and Chinese skill selection across five milestones. The existing skill authoring and approval workflow governs creation.

## 1 Baseline
Captured the original router results for 23 regression and 13 held-out prompts. Added 48 labeled development prompts. Earlier probes showed an ambiguous English paraphrase, a missed Chinese request and an injected definition question.

## 2 PowerPoint rules
Complete. All four original probes returned the expected decisions. Verified file-specific explanations and diagram routing.

## 3 Shared matching
Complete. Added normalized matching, Han character pairs and action-based evidence. The first development comparison improved from 19 to 43 correct decisions out of 48.

## 4 Host verification
Complete. Verified Codex hook decisions and MCP search against both the core and mixed-source catalogs.

## 5 Rollout checks
Complete. All 58 unit tests passed with local HTTP sockets enabled. Four focused tests also passed after the final source-filter adjustment.

| Evaluation | Before | After |
|---|---|---|
| Development set, correct decisions | 19 of 48 | 43 of 48 |
| Chinese requests, correct decisions | 0 of 8 | 8 of 8 |
| Mixed-language requests, correct decisions | 2 of 8 | 8 of 8 |
| Fixed regression set, correct decisions | 22 of 23 | 22 of 23 |
| Held-out set, correct decisions | 9 of 13 | 10 of 13 |
| New wrong automatic choices on fixed and held-out sets | — | 0 |
| Warm p95, fixed regression set | 220 ms | 160 ms |
| Warm p95, held-out set | 195 ms | 144 ms |

Latency measures in-process routing on the same machine and core catalog. The development set still has three suggestions and two wrong automatic choices. Optional dense retrieval was outside the measured configuration.
