# Changelog

All notable changes to the RESPA Readiness Evidence Bundle Profile.

## [0.1] — 2026-05-29

### Added

- Initial draft profile (`profile.json`).
- Ten obligation families: Loan Estimate (TRID), Closing Disclosure (TRID), Section 8 anti-kickback, Affiliated Business Arrangement, Escrow account rules, ECOA Reg B recordkeeping, HMDA reporting, Fair-lending program, GLBA Safeguards, AI vendor procurement controls.
- `audit_stream_emission` conventions.
- Canonical example: Pacific Coast Mortgage's 2026 Q3 RESPA Readiness Bundle with 22 items + 1 Decision Card decision document spanning all ten families.
- Worked content file: Decision Card-conforming `remediation-pending` decision for the VendorR LoanDecision v5.2 San Bernardino County tract Latino disparate-impact event (cross-references the title-chain-evidence-incident-card-profile sibling).
- Standing public-language guardrail embedded in `profile.json.language_guardrail`.

### Not yet

- Phase 1 conformance checker.
- 50-state mortgage-licensee + real-estate-commission overlay (planned via `state-real-estate-ai-disclosure-tracker` sibling).
- Commercial real estate + Reg Z + Reg X overlay (Phase 2).
