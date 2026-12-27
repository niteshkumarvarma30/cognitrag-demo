# GitHub Pull Request — PR #12: Fix Staging Stripe Key Rotation (Resolves BILL-201)

- **Author:** Arjun Mehta (@arjun)
- **Reviewers:** Ananya Verma, Priya Sharma
- **Status:** Merged into `main`
- **Commit:** `a4f92c1`

## Summary
- Updated AWS Secrets Manager configuration for staging EC2 checkout service.
- Replaced `sk_live_` keys with `sk_test_` sandbox keys.
- Added startup guard check so production keys are rejected in staging environments.
- Verified checkout session creation returns `200 OK` (no more `401 Unauthorized`).
- Production launch for Q3 Checkout Migration remains committed for **November 20, 2026**.
