# WLLFM 2026 manuscript and artifact notes

`main.tex` is the anonymous IEEE conference manuscript for the Fourth Workshop
on Large Language and Foundation Models (WLLFM 2026), co-located with IEEE
BigData 2026. It presents a standalone 30-case, six-model study and contains
Open Science, LLM Usage Considerations, and Ethical Considerations sections.

Build from this directory with an IEEE-compatible LaTeX installation:

```text
pdflatex main.tex
pdflatex main.tex
```

Keep the compiled review PDF outside the anonymous artifact unless the venue
specifically requests it in the artifact repository.

Experiment entry points:

- `../../scripts/wllfm_audit.py`: data-integrity and statistical audit
- `../../scripts/wllfm_run.py`: pinned, resumable model runs
- `../../scripts/deterministic_audit.py`: deterministic verifier
- `../../tests/test_deterministic_audit.py`: 160 seeded conformance fixtures
- `../../scripts/verify_manuscript_claims.py`: offline cross-check of manuscript numbers
- `../../scripts/family_stratified_audit.py`: judge-excess test by source family on the 60 audited claims (output: `../../scoring/wllfm/family_stratified_audit_v1.json`)

Human validation in the anonymous release bundle:

- `HUMAN_VALIDATION.md`: reviewer and coordinator procedure
- `../../reviews/wllfm-human-validation-packet.xlsx`: blinded review packet
- `../../reviews/reviewer-A-completed.xlsx`: anonymized completed Reviewer A workbook
- `../../reviews/reviewer-B-completed.pdf`: completed Reviewer B review
- `HUMAN_VALIDATION_RESULTS.md`: derived agreement and decision summary
- `HELDOUT_PROTOCOL.md`: frozen-verifier protocol for new cases

Keep author names and affiliations out of the review version. Confirm all
submission metadata against the registered title and abstract before upload.
