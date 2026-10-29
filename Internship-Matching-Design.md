Approach
The MVP uses a deterministic, weighted matching algorithm.

It compares a student’s profile with internship requirements and produces:
- A suitability score.
- A breakdown of contributing factors.
- Matched skills.
- Missing or underdeveloped skills.
- Eligibility and availability information.
The score supports human decisions. It does not automatically select or reject candidates.
Step 1: Check Eligibility
Before ranking an internship, check:
- The internship is published and accepting applications.
- The application deadline has not passed.
- The student meets any explicitly mandatory skill requirements.
- The student’s stated availability covers the required internship period.
Missing availability produces an “Availability not confirmed” label. A known date conflict produces an “Availability conflict” label.

Opportunities that fail a mandatory condition can remain discoverable with an explanation, but applications are blocked until that condition is met.

Step 2: Calculate Suitability
Match Score =
    (Skill Fit × 0.60)
  + (Project Evidence × 0.20)
  + (Career Interest Fit × 0.15)
  + (Work Preference Fit × 0.05)
Each component is normalized to a value between 0 and 100.
Skill Fit — 60%
Compare the student’s proficiency with the target proficiency for each required skill.
Skill Coverage =
    min(Student Proficiency / Required Proficiency, 1)

Skill Fit =
    Average Skill Coverage × 100
A missing skill receives a coverage value of zero. The MVP treats required skills equally within this component.
Project Evidence — 20%
Measure how many required skills are associated with at least one student project.
Project Evidence =
    Required Skills Supported by Projects
    / Total Required Skills
    × 100
Multiple projects supporting the same skill do not increase its contribution beyond full coverage.
Career Interest Fit — 15%
Use a shared catalogue of career areas, such as mobile development, web development, data analysis, and networking.
Career Interest Fit =
    Internship Career Tags Matching Student Interests
    / Total Internship Career Tags
    × 100
Work Preference Fit — 5%
Award full coverage when the internship’s work arrangement and applicable location match the student’s stated preferences.

For the MVP, this component is either 100 or 0.
Example
An internship requires:
- Swift: level 3
- SQL: level 2
- Communication: level 3
A student reports:
- Swift: level 3
- SQL: level 1
- Communication: level 3
The skill coverage is:
Swift:          3 / 3 = 1.00
SQL:            1 / 2 = 0.50
Communication:  3 / 3 = 1.00

Skill Fit = ((1.00 + 0.50 + 1.00) / 3) × 100
          = 83.33
If project evidence is 66.67, career interest fit is 100, and work preference fit is 100:
Match Score =
    (83.33 × 0.60)
  + (66.67 × 0.20)
  + (100 × 0.15)
  + (100 × 0.05)

Match Score ≈ 83%
The explanation should highlight strong Swift and communication coverage, with SQL as a development area.
Matching Safeguards
- Academic marks are excluded from the MVP score.
- Protected personal characteristics are excluded.
- Skills are labelled as self-reported unless separately verified.
- Missing student information earns no credit in the relevant component.
- Employers must provide at least one required skill and one career tag before publishing.
- Scores use full precision internally and are rounded for display.
- Equal scores are ordered consistently, using the most recently published opportunity.
- Weights and rules are versioned.
- An application stores a score snapshot and algorithm version so later profile edits do not silently rewrite its original assessment.