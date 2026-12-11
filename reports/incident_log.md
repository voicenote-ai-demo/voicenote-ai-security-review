# VoiceNote AI – Incident Log

## INC-001 – Admin (secret) API key shown and shared

| Step | What happened |
|---|---|
| **Date** | 11 Dec 2026 |
| **1. Notice** | During the admin key check, the Supabase secret key was shown on screen and shared in a screenshot. |
| **2. Report** | Found and handled by the Owner. |
| **3. Stop it** | Created a new secret key (`backend_key_2`). Deleted the old leaked key. |
| **4. Fix it** | Also turned off old (legacy) JWT keys, so only one admin key exists. Checked the key is hidden. |
| **5. Tell others** | No customer data was accessed (no app used the key, data is fake). Bank did not need to be told. |
| **6. Learn** | Rule added: never click "Reveal" on secret keys during checks. Audit log confirmed the actions. |
| **Proof** | EV-27, EV-28, EV-29, EV-30, EV-32 |
| **Status** | Closed, same day |
