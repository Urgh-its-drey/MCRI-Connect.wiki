Student Stories
ST-01: Create a competency profile
As a student, I want to record my skills, interests, availability, and experience so that employers and the matching system can understand my suitability.

Acceptance criteria:
- I can create and update my profile.
- I can select skills from a shared skills catalogue.
- I can assign a proficiency level from 1 to 5 to each skill.
- I can select career interests and preferred work arrangements.
- I can record my available internship dates.
- Required fields are validated before saving.
ST-02: Showcase project evidence
As a student, I want to add completed projects so that I can demonstrate how I have applied my skills.

Acceptance criteria:
- I can add a project title, description, and optional repository or demo URL.
- I can associate catalogue skills with each project.
- I can edit or remove my projects.
- Project evidence appears alongside the relevant skills on my profile.
- A project link is presented as supporting evidence, not automatically verified proof.
ST-03: Discover suitable internships
As a student, I want to see internships ranked by suitability so that I can focus on relevant opportunities.

Acceptance criteria:
- I can view published internships with open application deadlines.
- Recommendations display a match score.
- Each recommendation explains matched skills and skill gaps.
- Opportunities with missing availability information are labelled accordingly.
- Internships that fail an employer’s stated eligibility conditions explain the reason.
ST-04: Apply for an internship
As a student, I want to apply using my profile so that I can express interest in an opportunity.

Acceptance criteria:
- I can read the internship details before applying.
- I can submit an optional application note.
- The system prevents duplicate applications to the same internship.
- The system prevents applications after the deadline.
- A successful application appears in my application tracker.

ST-05: Track recruitment progress
As a student, I want to see my application status so that I know what action to take next.

Acceptance criteria:
- I can view my applications and their current statuses.
- I can withdraw an active application.
- I can accept or decline an offer.
- Accepting an offer creates a confirmed placement.
- I cannot accept a second placement while I already have an active placement.

Employer Stories
EM-01: Publish an internship
As an employer, I want to describe an internship and its requirements so that suitable students can discover it.

Acceptance criteria:
- I can create and edit draft internships for my organization.
- I can specify responsibilities, required skills, target proficiency, dates, location, work arrangement, and deadline.
- I can identify skills that are mandatory eligibility conditions.
- I can publish only after my organization has been verified.
- I can close an internship to new applications.
EM-02: Review applicants
As an employer, I want to review applicant profiles and competency evidence so that I can make informed recruitment decisions.

Acceptance criteria:
- I can view applications to my organization’s internships.
- I can see each applicant’s skills, projects, experience, and application note.
- I can view the match score and its explanation.
- I can sort applicants by match score or application date.
- Access is limited to students who applied to my organization.
EM-03: Manage recruitment decisions
As an employer, I want to update application statuses so that students and program managers can follow recruitment progress.

Acceptance criteria:
- I can move applications through the permitted recruitment stages.
- I can shortlist, mark an interview stage, make an offer, or reject an application.
- Each status change records the actor and timestamp.
- I cannot accept an offer on a student’s behalf.

Program Manager Stories
PM-01: Monitor student readiness
As a program manager, I want to see profile completeness and competency information so that I can identify students who need support.

Acceptance criteria:
- I can view students in the MCRI cohort.
- I can identify incomplete profiles and missing project evidence.
- I can review skill gaps against internship requirements.
- Profile completeness is shown separately from internship suitability.

PM-02: Monitor applications and placements
As a program manager, I want a centralized overview so that I can coordinate placements effectively.

Acceptance criteria:
- I can see student, internship, application, and active placement counts.
- I can filter students by placement status.
- I can view applications grouped by recruitment stage.
- Confirmed placements identify the student, employer, internship, and acceptance date.

PM-03: Verify employers
As a program manager, I want to verify employer organizations so that published opportunities come from reviewed organizations.

Acceptance criteria:
- I can view organizations awaiting verification.
- I can approve or reject an organization with a recorded reason.
- Unverified organizations can save drafts but cannot publish internships.
- The system records who made the verification decision and when.