# Supabase Security Checklist (C-16)

**Project:** voicenote-ai
**Checked by:** Noor
**Date:** 12 Dec 2026
**Review:** every 3 months (next: 12 Mar 2027)

| # | Check | Yes / No | Proof |
|---|---|---|---|
| 1 | 2-step login ON for my Supabase account | Yes | EV-05 |
| 2 | RLS ON for every table | Yes | EV-06, EV-11 |
| 3 | Storage bucket is private | Yes | EV-07, EV-10 |
| 4 | SSL enforced | Yes | EV-12 |
| 5 | Security Advisor shows 0 warnings | Yes | EV-25 |
| 6 | Old (legacy) API keys turned off | Yes | EV-30 |
| 7 | Secret key never used in app or code | Yes | EV-22, EV-28 |
| 8 | Strong passwords (12+ characters, symbols) | Yes | EV-39 |
| 9 | Anonymous sign-ins OFF | Yes | EV-41 |
| 10 | Free plan with spend cap (no surprise bills) | Yes | EV-40 |
| 11 | Only needed people in the team | Yes | EV-34 |
| 12 | AI data sharing with Supabase OFF | Yes | EV-03 |
| 13 | New user sign-ups turned OFF (only staff should log in) | Yes | EV-41 |
| 14 | Network restrictions set (only allowed IPs can reach the database) | No | EV-42 |

## Result

13 out of 14 checks passed.

## Notes

- Finding (check 14): the database can be reached from any IP address. Risk is low because we never connect to the database directly and the database password is strong, but anyone on the internet can try. Decision: record as a finding and accept for now (see risk acceptance note).

- Things the free plan cannot do: force MFA for all members, automatic backups, company audit log, leaked-password check. See the risk acceptance note.
