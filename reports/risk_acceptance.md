# Risk Acceptance Note

**Company:** VoiceNote AI
**Version:** 1.0
**Owner:** Noor
**Approved by:** Noor Fatima (Owner) – 12 Dec 2026
**Next review:** 12 Mar 2027, or earlier if we get a real customer or move to a paid plan

## Why this note exists

Some problems cannot be fixed on the free plan, or are low risk for a 1-person company that uses only fake data. Instead of hiding them, we write them down, say what we do instead, and decide when to look again.

## Accepted risks

| # | Problem | Control | Risk | Why we accept it for now | What we do instead | Fix when |
|---|---|---|---|---|---|---|
| R-01 | Supabase cannot force 2-step login for all members | C-03 | Medium | Free plan limit. Only 1 member | Owner has 2-step login ON (EV-05). Checked in every access review | First new team member, or paid plan |
| R-02 | Lowest Supabase role (Developer) can still delete data | C-05 | Medium | Free plan has no read-only role. Only 1 member | No other members added. Access review every 3 months | First new team member |
| R-03 | GitHub branch protection is not enforced | C-20 | Low | Free plan limit for private repos. Only 1 person changes code | Owner reviews own changes. Repo is private | Second developer joins |
| R-04 | No company audit log; logs kept only a short time | C-22, C-23 | Medium | Free plan limit | Weekly manual log check with written record (data_rules.md, EV-43) | Paid plan |
| R-05 | No automatic backups | C-25 | Medium | Free plan limit | Weekly manual export + restore test every 3 months | Paid plan |
| R-06 | Leaked-password check not available | C-02 | Low | Pro plan feature | 12+ character passwords with symbols (EV-39) | Paid plan |
| R-07 | Database can be reached from any IP address | C-16 | Medium | Not sure yet what blocking would break. We never connect directly | Strong database password. Sign-ups off (EV-41). RLS on all tables | Test network restrictions before first real customer |
| R-08 | Only 1 person runs everything (key person risk) | C-07 | Low | Company has 1 person | All rules and steps are written down in policies | First new team member |
| R-09 | No auto-delete of old data | C-14 | Low | Free plan has no auto-delete | Monthly manual delete with a record (data_rules.md) | Paid plan or app code |
| R-10 | Fake data copy is kept in GitHub | C-15 | Low | Data is fake and the repo is private | Real data must never go to GitHub | Before first real customer |
| R-11 | AI safety rule can still be tricked | C-28 | Medium | Only 1 trick tested. AI rules are not a strong lock | Human checks important notes. SECURITY ALERT rule (EV-44) | Before real use: block private data from reaching the AI in code |

## Not accepted (must be fixed)

| # | Problem | Action | By |
|---|---|---|---|
| F-01 | Backup was on the laptop | Checked 12 Dec 2026: backup file no longer in Downloads. Future backups go to a private Google Drive folder (data_rules.md) | Closed |
| F-02 | GitHub and Supabase 2-step login recovery codes saved as files in Downloads | Write codes on paper (kept safe at home) or in a password manager, then delete the files and empty the Recycle Bin. Done 12 Dec 2026 (confirmed by Noor) | Closed |

## Approval

I understand these risks and accept them until the next review.

Signed: Noor Fatima (Owner)  Date: 12 Dec 2026
