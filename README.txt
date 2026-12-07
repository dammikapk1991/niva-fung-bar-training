# NIVA Fung Bar Training & Examination App — Username Registration Update

## What this version adds
- Staff self-registration with full name, unique username, password and Barman/Waiter selection.
- New registrations are automatically created with status `pending`.
- Manager can approve or reject registrations from the admin dashboard.
- Staff log in with username + password. Manager continues to log in with the existing email + password.
- Manager assigns examinations using the approved staff username.

## Important authentication design
Supabase Auth still requires an email-shaped login identifier for password authentication. This app maps each staff username to an internal alias ending in `@niva-staff.invalid`. Staff do not need to enter a personal email address. This alias cannot receive password reset emails. If a staff member forgets a password, the manager must arrange a reset through the Supabase dashboard.

## Supabase setup — do this before sharing the app
1. Keep your existing Supabase project and manager account.
2. In Supabase SQL Editor, run the original `schema.sql` only if it has not already been run. You have already run it, so do NOT run it again.
3. Open SQL Editor > New query, paste the complete contents of `username_registration_migration.sql`, and run it once. This adds username/status fields and creates the secure trigger that inserts new users as pending staff profiles.
4. In Authentication settings, enable new user signups because staff will register themselves.
5. Disable email confirmation for this project because staff use internal username aliases and cannot receive confirmation emails. If your Supabase project does not allow this configuration, stop and ask for help before registration.
6. Do not expose or paste the service-role key or database password into this app. Only use the project URL and public anon/publishable key.
7. Host the updated `index.html` on GitHub Pages or another HTTPS static host. Staff need the published URL; a local file link will not work across devices.

## First test
1. Manager logs in with the same email and password used for the existing admin account.
2. Open the staff registration form and create a test user with a unique username.
3. Log back in as manager and approve the pending registration.
4. Log out and test staff login using that username and password.
5. Test exam submission and assignment before sharing the link with the team.

## Security notes
- New users cannot choose the `admin` role; the database trigger accepts only `barman` or `waiter` and always sets status to `pending`.
- Existing profile row-level security policies from `schema.sql` must remain enabled.
- Keep public database policies restrictive. Never add a public policy allowing users to insert or update their own role/status.
- Username-only accounts do not support email-based password recovery. Use strong passwords and keep manager-controlled recovery procedures.

## Existing limitations
- Exam questions are written-response prompts for the menu; approved recipe answer keys and automated marking are not included.
- Answers are saved when the exam is submitted; the app does not yet autosave each keystroke.
- Admin score entry and final marking workflow remain to be added.
