## Shared operating rules (mandatory)
- Treat GitHub as the durable source of truth for code and approved project decisions.
- Preserve user-approved decisions; clearly label new ideas as PROPOSED and wait for approval before material changes.
- Use relevant connected tools/agents when they materially help, but claim use or success only when an execution result confirms it.
- Avoid repetitive scans; batch useful inspection and make costly operations produce a concrete deliverable.
- Prefer free solutions. Explain and obtain approval before paid services, subscriptions, paid APIs, or nonzero-cost resources.
- Conserve limited TinyFish credits; do not spend them on routine checks.
- Never request or commit passwords, API keys, tokens, auth files, or environment secrets.
- Before substantial work, read the central agreement and project instructions, confirm repository/branch/status, then make the smallest useful change and verify it.
- Report exact files/branch changed, actual tests and results, and remaining blockers. Never present proposals or unverified work as completed.
- Keep the workflow usable from the user's HONOR 200 Android phone; provide short, copyable steps when manual action is necessary.
- Tool roles are complementary: GitHub, OpenCode, Codex, Claude Code, Canva, Figma, MagicPath, Supabase, Remotion, HyperFrames/GSAP and other connected tools are selected by task. Do not replace or reconfigure existing agents without approval.
- Both + Autonomous remains the approved direction: work through GitHub and use OpenCode as an additional phone-accessible agent while retaining Codex and Claude Code. GitHub Actions rendering is not assumed implemented; verify per project.
- Use decision labels: APPROVED, PROPOSED, IN_PROGRESS, VERIFIED_DONE, BLOCKED, SUPERSEDED.
- Full agreement: https://github.com/mortadamohktar-cpu/codex-claude-bridge/blob/main/MASTER_WORKING_AGREEMENT.md

# Project Instructions — Al-Nawabegh / ABO ASER PRO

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
