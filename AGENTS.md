# Project Instructions — Al-Nawabegh / ABO ASER PRO

## Mandatory shared agreement
Before substantial work, read the central rules:
https://github.com/mortadamohktar-cpu/codex-claude-bridge/blob/main/MASTER_WORKING_AGREEMENT.md

These local instructions supplement the central agreement. If they conflict, preserve user-approved project decisions and ask before changing them.

## Project identity and direction
- School: مدرسة النوابغ الخاصة (Al-Nawabegh Private School).
- Product direction: complete the school system first, then evolve the reusable commercial product as ABO ASER PRO.
- Repository: mortadamohktar-cpu/al-nawabegh-school.
- Main branch: main. Confirm the active branch before any branch-specific operation.

## Product and ownership decisions
- Build independent copies/versions for each client school.
- The user retains code ownership; client schools receive usage licenses.
- Hosting arrangements depend on the individual client agreement.
- Reuse the application structure where appropriate, but isolate each school's identity, data, and Supabase configuration.

## UI and content requirements
- Arabic-first interface with correct RTL behavior.
- Preserve the established premium light visual direction and school identity.
- Do not casually replace approved colors, typography, logos, school wording, or layout decisions.
- Use the correct school name: مدرسة النوابغ الخاصة.
- Keep the school year and calendar data consistent with the project's approved content.

## Engineering requirements
- Treat Supabase schema, authentication, roles, and Row Level Security as security-critical.
- Never weaken or disable RLS as a shortcut.
- Verify role permissions and data ownership before changing policies.
- Replace placeholders with complete, tested workflows; do not report a section complete merely because its UI exists.
- Preserve existing authentication and student-management flows unless a change is necessary and approved.
- Never commit secrets, service-role keys, access tokens, or environment files.

## Workflow
1. Inspect the relevant code and existing project notes before editing.
2. Identify the affected user roles, tables, policies, and screens.
3. Make focused changes and test the actual workflow, including failure cases.
4. Report files changed, tests performed, and any remaining blockers.
5. Record durable decisions and verified milestones in the project log.

## Status
These instructions document the user's established direction. Current implementation status must be verified from the repository and Supabase project; do not infer it from this document.
