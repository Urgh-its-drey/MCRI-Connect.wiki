# Integration and Acceptance Guide

Updated 30 October 2026. This page supplements the existing design and user stories. The [MCRI-Connect board](https://github.com/users/Urgh-its-drey/projects/4) is the live source for ownership and status.

## Status and evidence

The repository issues for the student screens (#8–#11), authentication (#3–#4), employer pipeline (#19), shared SQL work (#20–#22), integration (#18), and session verification (#23) were marked closed when reviewed. This records team-reported progress, not an independent certification of the deployed app. Password recovery UI #5 remained open. The follow-up tickets below ask for reproducible verification and fixes where needed; they do not replace or rename completed work.

## Follow-up ownership

- [#25 Signup confirmation and profile provisioning](https://github.com/Urgh-its-drey/MCRI-Connect/issues/25) — Nicolette2005. Verify confirmation callbacks, profile creation and safe signup roles.
- [#26 Live discovery and bookmarks](https://github.com/Urgh-its-drey/MCRI-Connect/issues/26) — Urgh-its-drey. Verify current listings, filters and account-specific saved opportunities.
- [#27 Application lifecycle](https://github.com/Urgh-its-drey/MCRI-Connect/issues/27) — Bongan16. Verify submission, duplicate prevention and employer-to-student stage updates.
- [#28 Profiles and readiness](https://github.com/Urgh-its-drey/MCRI-Connect/issues/28) — mabungutanatswa2018-create. Verify durable profile evidence and dashboard calculations.
- [#29 Explainable matching](https://github.com/Urgh-its-drey/MCRI-Connect/issues/29) — Bongan16. Verify scoring, missing information, explanations and repeatability.
- [#30 Manager overview and reports](https://github.com/Urgh-its-drey/MCRI-Connect/issues/30) — takue-cq. Verify authorization, placement updates and reconciled counts.
- [#31 Acceptance demo and handover](https://github.com/Urgh-its-drey/MCRI-Connect/issues/31) — wadzie08. Collect setup instructions, cross-role evidence and known limitations.

## Setup checklist

1. Open MCRIConnect.xcodeproj in Xcode and select the application scheme and a supported iOS simulator. Record the Xcode/iOS versions and commit tested.
2. Resolve the project's Swift packages. If the Supabase dependency is absent, add the official package https://github.com/supabase/supabase-swift and its Supabase product to the app target. Avoid adding a second copy of an existing dependency.
3. Configure the app's Supabase client with the intended project URL and publishable key (or legacy anon key). Keep one shared client and use the configuration mechanism in the checked-out app. Never embed a service-role/secret key in the iOS app, wiki or tickets.
4. Apply the versioned migrations from the SQL work in dependency order: shared identity/roles and organizations, profiles and evidence, opportunities and requirements, applications/history/placements, then policies and seed fixtures. Use the actual migration filenames from the integrated repository; do not recreate tables independently from this checklist.
5. Confirm email authentication, confirmation and recovery redirect URLs match the app's configured callback handling. Test a confirmation-pending account as well as a valid session.
6. Prepare isolated student, employer and program-manager test accounts. Assign privileged roles through the trusted administrative process, never editable signup metadata. Do not publish credentials.
7. Confirm the asset names used in code exist in Assets.xcassets: MatterBackgroundImage for the welcome background and MatterLogo for the splash logo. Keep the photo visible under the blue shade and verify white form fields have readable text.

## Integration contracts to verify

- Authenticated identity is the Supabase user ID. Profile ownership, bookmarks and applications must use that identity consistently.
- Swift model IDs, database UUIDs, date formats, nullable fields and status values must agree. Document the actual schema mapping alongside the implementation.
- Live data screens should use persisted records. Demo fixtures belong in previews or an explicit demo mode; a failed live request must not silently become successful sample data.
- Row-level security must enforce student ownership, employer access to their own opportunities/applications and authorized manager access. UI role checks alone are insufficient.
- Application transitions must follow an agreed workflow and preserve actor/time history. Students must not be able to award themselves a hiring decision.
- Matching must show the inputs and component breakdown behind the score. Verify the implemented weights and normalization in #29 rather than presenting an unverified formula as deployed behavior. Recommendations support human review.

## Demo sequence and acceptance evidence

1. Sign in as a student, complete profile evidence, and reopen the app to prove persistence.
2. Find a relevant internship and explain the matched and missing competencies.
3. Bookmark it, submit one application, and demonstrate duplicate prevention.
4. Sign in as the employer, review that application and make an allowed stage change.
5. Return to the student tracker and verify the saved change appears after refresh.
6. Sign in as a program manager and reconcile the application and placement totals with the records just changed.
7. Show one denied cross-account request, one recoverable network error, and sign-out/session restoration.

For each run record the commit, device/OS, test role, steps, expected result, actual result and screenshot or log evidence with personal data removed. Link defects to issues and retest the affected workflow. Do not mark an acceptance item complete solely because its screen renders.

## Completion and known limitations

The new tickets define acceptance targets; this documentation update does not claim those tests have passed. The documentation owner should replace this paragraph with the dated test results, known defects and demo constraints after #31 is executed. Keep existing issue statuses and names intact, and use the board for current progress.
