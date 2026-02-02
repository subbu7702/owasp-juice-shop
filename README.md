# OWASP Juice Shop – Defensive Security Analysis

## Objective

Explore application security from a defensive perspective by identifying misconfigurations and access control weaknesses.

## Setup

- OWASP Juice Shop (Docker)
- OWASP ZAP (Passive Scan)

## Key Observations

- Certain protected routes (e.g. `/basket`, `/wallet`) are accessible without authentication, but do not expose user-specific data.
- Multiple security headers are missing or misconfigured.
- Third-party analytics scripts are present.

## Findings (High level)

- Broken Access Control (low impact)
- Security Misconfiguration
- Cryptographic / Transport configuration gaps

## Tools & Techniques

- Manual exploration
- Passive scanning using OWASP ZAP
- OWASP Top 10 mapping

## Defensive Takeaway

Security issues often arise from partial or inconsistent enforcement rather than complete failure. Early detection through passive analysis helps reduce future attack surface.
