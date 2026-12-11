# VoiceNote AI – Data List (Data Inventory)

**Owner:** Noor Fatima Jabbar (Owner)
**Date:** 11 Dec 2026
**Next review:** 11 Mar 2027

| # | Data | Where is it kept? | Private or public? | Who can see it? | Real or fake? | Sensitive? |
|---|---|---|---|---|---|---|
| D-01 | Call recordings (10 call notes) | Supabase Storage, `calls` bucket | Private | Owner only | Fake | High (if real) |
| D-02 | Call recordings (copy) | GitHub, `data` folder | Private repo | Owner only | Fake | High (if real) |
| D-03 | Customer list (20 customers) | Supabase database, `customers` table | Private (RLS ON, outsiders blocked) | Owner only | Fake | High (if real) |
| D-04 | Customer list (copy) | GitHub, `data` folder | Private repo | Owner only | Fake | High (if real) |
| D-05 | Backup of customer list | Owner's laptop (Downloads folder) | Private | Owner only | Fake | High (if real) |
| D-06 | Screenshots (evidence) | GitHub, `evidence` folder | Private repo | Owner only | Real (no customer data, emails blurred) | Low |
| D-07 | Policies and reports | GitHub, `policies` and `reports` folders | Private repo | Owner only | Real | Low |

## Findings
1. **Customer data is kept in more than one place** (Supabase and GitHub). With real data, customer data should **not** be stored in a code folder (GitHub). Accepted here only because the data is fake.
2. **The backup is on a personal laptop** (Downloads folder). With real data, backups should be kept in a safe, encrypted place, not on a personal laptop.
3. **All data is fake**, so no real customer is at risk.
