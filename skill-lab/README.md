# Skill lab

Tests of Claude skills on high-ticket marketing and sales work.

- `app/index.html`: the web app (dashboard, one tab per skill, guide). Results load from the app's own database, collection `skills`.
- `results/<skill>.json`: the report saved to the app for each skill.
- `tests/<skill>/briefs` and `outputs`: the exact briefs and unedited outputs.

Adding a skill: write briefs, run about 10 tests (easy, real ×3, hard, wrong information, combined, plus the real, hard and wrong-information jobs without the skill), have the real-work outputs judged blind, save the report, then write it to `skills/<skill>`. The new tab and dashboard row appear on their own.

Scores: 6 factors, 5 checks each, 0 to 2 points per check. Level is set by the lowest of quality, high-ticket fit, consistency and handling bad information: L1 below 6, L2 from 6, L3 from 8. Invented facts cap a skill at L1. The user's blind pick (`picks/<skill>`) sets the last "better than no skill" check. All clients in the briefs are fictional.
