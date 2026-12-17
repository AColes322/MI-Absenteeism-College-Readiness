Chronic Absenteeism and College Readiness in Michigan Schools, 2023–26

A Power BI report exploring whether Michigan schools with higher chronic absenteeism also have lower college readiness, 
built from public MI School Data downloads.

Author: Amanda J. Coles | Built: Dec. 12–14, 2026 (13 hours) | Tool: Power BI Desktop

Fictional Scenario
After a CBS News Detroit report on a proposed statewide attendance policy (Dec. 11, 2026), 
a constituent asks Michigan's Center for Educational Performance and Information (CEPI) whether 
chronically absent students do worse in school, specifically in college readiness.

Constituent's Question: Is there a relationship between chronic absenteeism and college readiness? 
If we get more students in class, will they be more ready for college?

Requirements gathered for the report:
-- Explain the relationship between chronic absenteeism and college readiness
-- Filter by student group (gender, race, and other tracked categories)
-- Filter by school level
-- Cover the last 3 school years (2023–24 through 2025–26)
-- Include basic information on schools, absenteeism, and college readiness

Data
CEPI, "Attendance, Statewide" (2023–24 through 2025–26), mischooldata.org
CEPI, "College Readiness (Includes SAT Data), Statewide" (2023–24 through 2025–26), mischooldata.org

Definitions
Chronic absence (federal definition): students enrolled in a district or school for 10+ consecutive days 
who missed 10% or more of the possible scheduled days
College readiness: 11th-grade SAT takers meeting both benchmarks (480 Reading and Writing, 530 Math)

Caution: Public data suppresses small groups for student privacy, so this report may not match the granularity or accuracy of official sources.

Report pages
-- Overview: scenario, purpose, requirements, and sources
-- Relationship: scatter plot of college readiness vs. chronic absence by school, with trend line; yearly averages by subgroup
-- Insights and cautions: correlation coefficients by student subgroup and school year
-- Michigan schools: counts by school level, locale, and authority type
-- Chronic absence: distribution of schools, median and weighted rates
-- College readiness: distribution of schools, with exact, suppressed, and upper-bound values flagged
-- Data cleaning and validation
-- References

Slicers on the analysis pages filter by school year, student subgroup, and school level.

Findings
There is a small downward trend: schools with higher chronic absenteeism generally have lower college readiness.
Correlation coefficients show a weak negative correlation for almost all subgroups across 2023–26. 
Exceptions: 2025–26 American Indian and Alaska Native students (a small group affected by privacy suppression) 
and 2023–24 and 2024–25 Students with Disabilities (worth exploring).
A negative correlation does not mean that higher chronic absenteeism causes lower college readiness at the school level. 
Class size, school funding, teacher experience, and student characteristics not in this data may also matter.

Recommendation: Explore which educational outcomes improve with better attendance, and which other interventions 
might have a more concrete impact on college readiness.

Data cleaning (Power Query)
-- Matched column and value names across files (e.g., ISDCode to IsdCode, "English Language Learners" to "English Learners")
-- Set state privacy-suppression codes (*, <3, <10) to null
-- Set boundary values (>95% and <5%) to 95 and 5
-- Assigned data types (text for school identifiers, whole numbers for counts, decimals for percentages)
-- Filtered out code 00000 to remove district, ISD, and state summary rows
-- College readiness thresholds: added a custom column flagging each value as exact, upper bound, lower bound, or suppressed, 
then converted values such as <=50% to 50

Not yet addressed: In 2023–24, International Academy's rows are split across student sending districts; 
from 2024–25 on it is reported under one district. Needs investigation.

Files
Coles_MI_Attendance_College_Readiness_by_School_2023-26_FINAL.pdf: full report export
Attendance_College_Readiness_by_School_2023-26.pbix file: Power BI source (if included)

AI use:
Claude (Anthropic) was used for cross-checking and renaming downloaded files, brainstorming, 
Power BI and DAX instruction look-up, citation formatting, and review of drafts. Full references are on page 8 of the report.
