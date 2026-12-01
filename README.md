# SQX Strategy Lab

Twice a week, a scheduled Claude run (Mon & Thu evening, New York time) follows `PROMPT.md`. Each run:
1. reads `JOURNAL.md` and any new files in `results/`
2. researches 2–3 new claimed strategies
3. writes SQX-ready Strategy Cards to `strategies/<name>_vN.md` (AlgoWizard rules, Builder settings, test matrix)
4. diagnoses your results (long vs short bleed, timeframe, hour/day, regime) and writes improved versions
5. updates `JOURNAL.md` and writes a run summary to `runs/YYYY-MM-DD.md`

## Your part
Run the test matrix in SQX, then add results to `results/<strategy>_<version>_<timeframe>.md` using the results template in `PROMPT.md`, and push to this branch. Fill in the Setup section of `JOURNAL.md` once.
