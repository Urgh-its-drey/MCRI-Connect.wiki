SB-01: Authentication and User Roles
As a user, I want to sign in securely and access the features assigned to my role so that I can use MCRI Connect appropriately.

Priority: P0

Acceptance criteria:
- Supabase Auth supports email and password registration, sign-in, and sign-out.
- Each authenticated user has a corresponding profiles record.
- Supported roles are student, employer, and program_manager.
- Public registration permits student or employer accounts.
- Program manager accounts are assigned through a trusted administrative process.
- Users cannot change their own role.
- The SwiftUI developer can retrieve the current user’s profile and role.
SB-02: Student Profiles and Competencies
As a student, I want my profile, skills, interests, and availability saved so that the system can recommend suitable internships.

Priority: P0

Acceptance criteria:
- Store student biography, programme, experience summary, availability dates, location preference, and work arrangement preference.
- Store skills in a shared skills catalogue.
- Link students to skills using student_skills.
- Skill proficiency must be an integer between 1 and 5.
- Prevent duplicate skill entries for the same student.
- Store career interests using a shared catalogue.
- Students can create and update only their own profile information.
- Reject invalid date ranges.
Main tables: profiles, student_profiles, skills, student_skills, career_interests, student_interests.
SB-03: Student Project Evidence
As a student, I want to save projects and associate them with skills so that employers can review evidence of my competencies.

Priority: P0

Acceptance criteria:
- Store project title, description, and optional repository or demo links.
- Associate a project with one or more catalogue skills.
- Students can create, update, and delete only their own projects.
- A project cannot be linked to another student’s profile.
- Removing a project also removes its skill associations.
- Project evidence is labelled as student-provided, rather than verified.
Main tables: projects, project_skills.
SB-04: Employer Organizations and Verification
As an employer, I want an organization profile so that I can manage internship opportunities on behalf of my organization.

Priority: P0

Acceptance criteria:
- Store organization name, description, website, and verification status.
- Link employer accounts to their organizations.
- New organizations start with a pending verification status.
- Only program managers can approve or reject verification.
- Record the verification decision, reason, actor, and timestamp.
- Employers cannot edit their own verification status.
- Employer access is limited to organizations they belong to.
Main tables: organizations, organization_members.
SB-05: Internship Management
As a verified employer, I want to publish internship requirements so that suitable students can discover and apply for opportunities.

Priority: P0

Acceptance criteria:
- Store internship title, description, responsibilities, location, work arrangement, dates, and application deadline.
- Support draft, published, and closed statuses.
- Store required skills, target proficiency levels, and mandatory eligibility flags.
- Associate internships with career interest categories.
- Require at least one skill and one career category before publication.
- Only verified organizations can publish.
- Employers can manage only their organization’s internships.
- Students can read published opportunities but cannot read drafts.
- Validate internship dates and prevent publication with an expired deadline.
Main tables: internships, internship_skills, internship_interests.
SB-06: Explainable Internship Matching
As a student, I want ranked internship recommendations with explanations so that I can understand which opportunities suit me.

Priority: P0

Acceptance criteria:
- Provide a backend function that calculates matching results for the authenticated student.
- Calculate the score using:
Match Score =
    Skill Fit × 60%
  + Project Evidence × 20%
  + Career Interest Fit × 15%
  + Work Preference Fit × 5%
- Return a score between 0 and 100.
- Return the component scores, matched skills, and skill gaps.
- Return eligibility information separately from the suitability score.
- Identify missing availability and known availability conflicts.
- Missing student information earns no credit in the relevant component.
- Repeated project evidence cannot inflate coverage for the same skill.
- Identical inputs produce identical results.
- Include an algorithm version with each result.
- Calculate scores on the backend so the client cannot submit an authoritative score.
Suggested function: get_my_internship_matches().
SB-07: Internship Applications
As a student, I want to submit an internship application so that an employer can consider me for a placement.

Priority: P0

Acceptance criteria:
- An application links the authenticated student to an internship.
- Store an optional application note.
- New applications start with submitted.
- A database constraint prevents duplicate applications to the same internship.
- The backend checks that the internship is published and the deadline is open.
- The backend checks mandatory eligibility conditions.
- Students cannot submit applications on behalf of another student.
- Store the match score, breakdown, and algorithm version at submission.
- Create the application and its initial history entry in one transaction.
Main tables: applications, application_status_history.

Suggested function: submit_application(internship_id, application_note).
SB-08: Recruitment Status Updates
As an employer, I want to update application stages so that students and program managers can track recruitment progress.

Priority: P0

Acceptance criteria:
- Support these application statuses:
submitted
under_review
shortlisted
interview
offered
accepted
declined
rejected
withdrawn
- Enforce the permitted transitions on the backend.
- Employers can review, shortlist, mark an interview stage, offer, or reject applications belonging to their organization.
- Students can withdraw their own active applications.
- Students alone can accept or decline their own offers.
- Reject unauthorized or invalid transitions.
- Record the previous status, new status, actor, and timestamp.
- Update the application and history together in one transaction.
- Prevent direct table updates from bypassing these rules.
Suggested functions:
update_application_status(application_id, new_status)
withdraw_application(application_id)
respond_to_offer(application_id, response)
SB-09: Confirmed Placements
As a student, I want accepting an offer to create my placement so that all stakeholders have a consistent record of my internship.

Priority: P0

Acceptance criteria:
- Only an application currently marked offered can be accepted.
- Only the student who owns the application can accept.
- Acceptance creates one placement linked to the application.
- Store the acceptance timestamp and placement status.
- Prevent more than one placement for the same application.
- Prevent a student from holding more than one active placement.
- Application acceptance, placement creation, and history recording happen in one transaction.
- Concurrent acceptance requests cannot create conflicting placements.
Main table: placements.
SB-10: Program Manager Dashboard Data
As a program manager, I want summarized readiness and placement information so that I can coordinate internship activities.

Priority: P1

Acceptance criteria:
- Return total students, published internships, applications, and active placements.
- Return application counts grouped by recruitment stage.
- Identify students with incomplete profiles or no project evidence.
- Identify students without an active placement.
- Support filtering by student, organization, and status.
- Define profile completeness consistently and display it separately from match suitability.
- Restrict cohort-wide dashboard data to program managers.
Suggested function: get_manager_dashboard().

SB-11: Data Privacy and Access Control
As a platform user, I want my information accessible only to authorized people so that my data remains protected.

Priority: P0 — implement alongside every feature.

Acceptance criteria:
- Enable Row Level Security on every application table exposed through the API.
- Students can access their own private profiles and applications.
- Employers can read relevant competency information only for students who applied to their organization.
- Employers cannot access another organization’s applications.
- Program managers can access the MCRI cohort information required for placement coordination.
- Unauthenticated requests cannot access private records.
- Backend functions enforce caller identity and role.
- Privileged Supabase credentials are never included in the SwiftUI application.
- Test policies using separate student, employer, and manager accounts.
SB-12: Reproducible Setup and SwiftUI Handover
As a SwiftUI developer, I want a documented and reproducible backend so that I can integrate the application reliably.

Priority: P0

Acceptance criteria:
- Save schema, constraints, policies, and functions as versioned SQL migrations.
- Provide fictional seed data covering all three roles.
- Include at least three internships with different requirements.
- Include sample profiles that produce strong, partial, and weak matches.
- Document each backend function’s parameters, return fields, permissions, and expected errors.
- Provide example request and response payloads.
- Document the project URL and client-safe configuration separately from privileged credentials.
- Verify the full application-to-placement workflow with the SwiftUI developer.