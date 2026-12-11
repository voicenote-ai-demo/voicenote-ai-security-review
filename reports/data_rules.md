# Data Rules – Delete, Backup, Log Check

**Company:** VoiceNote AI
**Version:** 1.0
**Owner:** Noor
**Approved:** 12 Dec 2026
**Next review:** 12 Jun 2027

## 1. Delete rule (C-14)

- Call recordings and call notes are deleted **90 days** after the call.
- Customer data is deleted **30 days** after a customer leaves, unless the bank asks to keep it longer.
- The free plan has no auto-delete, so the Owner checks and deletes old files **once a month**.
- Each delete is written down with the date and what was deleted.

## 2. Backup rule (C-25)

- The customer table is exported **every week**.
- The backup is saved in a **private Google Drive folder** with 2-step login on, not on the laptop.
- Only the Owner can open the backup folder.
- A restore test is done **every 3 months**.

## 3. Log check rule (C-24)

- The Owner looks at the Supabase audit log **every Monday**.
- Look for: logins from new places, deleted data, new or deleted keys, new team members.
- Write the date and what was seen in the log check record.
- Anything strange is handled with the Incident Response Plan.

## Log check record

| Date | Checked by | What I saw | Anything strange? |
|---|---|---|---|
| 12 Dec 2026 | Noor | Last 24 hours of account audit log. All actions match my own work today: auth settings changed (password rules, sign-ups off), network settings viewed, API keys page viewed. "Create a temporary API key" entries happen when the dashboard pages open. Proof: EV-43 | No |
