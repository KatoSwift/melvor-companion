# Melvor Companion

A personal tracker for Melvor Idle characters — skills (Normal + Abyssal
Realm), goals/to-dos with ETC estimates, milestones, and notes.

Deployed as a static Cloudflare Worker (git-integrated — push to `main` to
deploy) at `melvor.swiftunicorn.com`, behind Cloudflare Access. Data lives in
the shared `swiftunicorn-hub` Supabase project, table `characters`
(`id` + a `data` jsonb blob per character, synced in realtime).
