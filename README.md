# FixMyHostel — Team SheBuilds

Timed 3-tier escalation tracker for college hostel safety and maintenance issues (food safety, switches & fans, beds & furniture, and water & hygiene).

 # FixMyHostel — Team SheBuilds

- **Live Prototype:** [Open FixMyHostel](https://achantatejaswi.github.io/fixmyhostel/)
- **Demo Video (90 sec):** [Watch Demo on Google Drive](https://drive.google.com/file/d/1M6qkIpIww7AjAOFGzGoUo7ISBRZ0Ar9N/view?usp=sharing)


## How It Works
- **Priority sorting:** Ranks `Safety` ahead of `Essential` and `Routine`, using report counts to break ties inside the same tier.
- **Smart duplicate merging:** Keeps room-level repairs separate while merging shared-area duplicates by block, floor, and category.
- **Department transfers:** Reassigns tickets across departments without resetting the original day counter and keeps a transfer trail.
- **3-tier escalation ladder:** Escalates unanswered tickets from Block Warden (Day 3) to Chief Warden (Day 5, CC Block Warden) to a grouped Principal Daily Digest (Day 7, CC both).
- **Student-verified closure:** Tickets close permanently only after the student taps **Confirm Fixed**.
- **Privacy-first demo:** Stores data locally in browser `localStorage` and leaves the optional demo WhatsApp number blank by default so clicking WhatsApp opens the visitor's own contact picker with no personal phone numbers stored in code.

## What's Next (v2)
- Shared cloud database (Firebase or Supabase) and college-email verification.
- Scheduled server-side escalation emails with automatic CC trails.
