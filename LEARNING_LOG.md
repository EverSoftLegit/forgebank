# Learning Log

## Module 01: SDLC & SSDLC (started 2026-12-08)

### Lesson 1.1: SDLC vs SSDLC, interbank transfer
- Covered: SDLC vs SSDLC, seven lifecycle phases, stakeholders, the AppSec Engineer's role
- Exercise 1.1: identified 8 security concerns for interbank transfer. PASSED (2026-12-10)
  - #1 BOLA on source account
  - #2 Server trusts client-supplied balance
  - #3 Account takeover via password reset
  - #4 Daily limit bypass via simultaneous requests
  - #5 Beneficiary swap after confirmation
  - #6 Alerts redirected via contact-detail change
  - #7 Switch timeout, retries and replay
  - #8 Insider abuse of back-office access
- Strengths: real-world attack experience; links concerns into attack chains
- Improved: naming the specific server-side weakness; formal writing style
- Weakness to keep working on: business consequences (scale, who bears the loss, regulatory and operational impact)
