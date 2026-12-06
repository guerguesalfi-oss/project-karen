PROJECT KAREN — Crew Portal

This is the first front-end page for the five contributors.

Before sharing:
1. Confirm the Supabase SQL setup completed successfully.
2. Confirm the RPC function `public.submit_crew_message(text, text)` exists and can be called by anon.
3. Replace placeholder contributor names in `private.crew_contributors` with the real five names.
4. Send each contributor only their own access code, privately.
5. Test with one code and verify a second submission with the same code is rejected.
6. Deploy this folder as a static website (GitHub Pages is suitable).

The Supabase publishable key is intended for browser use. Never put a database password,
secret key, or service_role key in this file.

Important: the access codes shown in the setup SQL are temporary placeholders. Rotate them
to fresh random values before distributing them. Do not publish the codes.
