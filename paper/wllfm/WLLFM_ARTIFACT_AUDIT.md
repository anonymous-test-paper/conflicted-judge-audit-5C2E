# WLLFM 2026 artifact audit

Audit scope: anonymous research artifact accompanying the WLLFM 2026
manuscript.

Venue: Fourth Workshop on Large Language and Foundation Models (WLLFM 2026),
co-located with the 2026 IEEE International Conference on Big Data.

Official venue listings:

- <https://bigdataieee.org/BigData2026/program/workshops/>
- <https://bigdataieee.org/BigData2026/>

## Venue alignment

- The manuscript uses the IEEE conference class and two-column layout.
- Repository labels, paths, verifier-version identifiers, and documentation use
  `wllfm` or `WLLFM 2026` consistently.
- The repository contains an anonymous manuscript source. Author names,
  affiliations, and personal identifiers are not introduced by this migration.
- The anonymous artifact URL may be included in the manuscript's Artifact
  Availability section and in the WLLFM submission record.

## Reproducibility coverage

- Thirty synthetic Android-forensics cases are stored under `cases/`.
- The artifact preserves 180 complete model responses across six systems.
- Claim annotations, deterministic verifier outputs, blinded author-review
  records, and derived agreement results are included.
- The conformance suite contains 160 seeded fixtures and exercises the same
  C1--C4 implementation used on the preserved model outputs.
- SHA-256 manifests cover the released files after the WLLFM migration.

## Anonymity and data handling

- No API key or provider credential is included.
- The benchmark uses synthetic cases, reserved domains and IP addresses, and no
  real malware sample, personal record, or operational target.
- Reviewer identities and backgrounds remain withheld in the anonymous release.
  The manuscript describes the two completed reviews as an author audit rather
  than external validation.

## Scope boundary

The executable checks cover four narrow error classes. Their results do not
validate the full five-dimension rubric and do not establish suitability for
autonomous forensic use. Seeded fixtures validate intended implementation
behavior, not recall over unrestricted natural-language outputs.

## Pre-upload checks

1. Run `python scripts/verify_manuscript_claims.py`.
2. Run `python tests/test_deterministic_audit.py`.
3. Confirm that no legacy venue label remains in tracked paths or text.
4. Verify `SHA256_MANIFEST.json` against the final repository state.
5. Confirm that the WLLFM submission title and abstract match `main.tex`.
