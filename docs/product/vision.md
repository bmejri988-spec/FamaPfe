# FamaPfe Product Vision

## 1. Purpose and product concept

FamaPfe is intended to help engineering students discover and apply for final-year internship (PFE) opportunities. The product brings together a professional student profile, internship discovery, profile-to-opportunity matching, application tracking, and AI-assisted preparation.

The product concept includes a website and mobile applications. The long-term vision includes web, iOS, and Android. The MVP platform and launch sequence are open decisions; simultaneous launch across all platforms is not assumed.

### Decision status

- **Confirmed concept:** Students can create a professional profile and upload a CV.
- **Confirmed concept:** AI extracts information from a CV to help build a structured candidate profile.
- **Confirmed requirement:** Students must be able to inspect, correct, complete, and confirm extracted information before it becomes their official profile.
- **Confirmed concept:** The platform discovers internship opportunities from different sources and matches them to student profiles, with explanations of why opportunities match.
- **Confirmed concept:** Students can manage opportunities and track applications.
- **Confirmed concept:** An AI assistant helps students prepare applications, identify missing information, and draft application materials.
- **Confirmed requirement:** The student remains in control and must approve any external application submission.
- **Confirmed long-term vision:** The product is intended to support web, iOS, and Android.
- **Open decision:** Which platform or platforms will be included in the MVP, and in what launch sequence.

## 2. Main user problems

The following problems are the product rationale implied by the approved concept. Their prevalence and relative importance still need validation with students.

- **Opportunity fragmentation:** Students may need to look across multiple sources to find relevant PFE openings.
- **Poor fit and prioritization:** Students may have difficulty identifying which openings fit their skills, interests, and constraints.
- **Application workload:** Preparing and adapting application materials for different opportunities can take significant effort.
- **Incomplete or unclear profiles:** Students may not know which information employers expect or which profile details are missing.
- **Application coordination:** Students may need a reliable way to remember opportunities, application status, and next steps.

## 3. Target users

### Primary user

- **Confirmed target:** Engineering students seeking a final-year internship (PFE).

### Other user groups

- **Open question:** The concept does not establish employers, recruiters, or universities as direct product users. They are not included as MVP user groups in this vision until that need is validated.

## 4. Core value proposition

FamaPfe aims to help engineering students find suitable PFE opportunities, understand why they may be a fit, and prepare and manage applications in one guided experience, while keeping students in control of their profile and any external submission.

This value proposition is a product recommendation derived from the approved concept. It should be tested with target students before being treated as a validated outcome.

## 5. Main product capabilities

The capabilities below describe the intended student journey. Inclusion in the long-term product concept does not, by itself, settle the MVP scope; MVP recommendations are in Section 6.

1. **Create and manage a professional profile** - provide and maintain structured candidate information.
2. **Upload and review a CV** - submit a CV for information extraction, then inspect, correct, complete, and confirm extracted information before it is saved as the official profile.
3. **Discover opportunities** - find PFE internships aggregated or otherwise surfaced from a limited, manageable set of reliable sources in the MVP. Source coverage may be limited, but a functional discovery mechanism is required for the MVP.
4. **Understand opportunity matches** - compare profile information with opportunity requirements and show understandable reasons for a match. Match explanations should not imply certainty about selection or employment outcomes.
5. **Manage opportunities and applications** - save or organize opportunities and track application progress.
6. **Prepare application materials** - help identify missing information and draft or adapt application materials for student review.
7. **Control external submission** - require the student's explicit approval before an application is submitted externally.

## 6. MVP and future scope

The MVP scope below is a **recommendation** for a small development team, based on the confirmed concept and constraints in the brief. It is not a confirmed delivery commitment. Final scope depends on source availability, platform decisions, and validation.

### Recommended MVP capabilities

- Student account and professional profile creation and editing.
- CV upload and AI-assisted extraction into structured profile fields.
- A required review flow allowing students to inspect, correct, complete, and confirm extracted information before it becomes the official profile.
- Functional internship discovery using a limited and manageable number of reliable sources. Discovery is core MVP scope; broad source coverage is not required for the MVP.
- Opportunity details and profile-based matching with explanations that identify relevant profile and opportunity information.
- Basic opportunity organization and application status tracking.
- AI-assisted identification of missing application information and drafting of application materials, with student review and editing.
- Explicit student approval before any external application submission. The brief requires approval but does not settle whether external submission itself must be supported in the MVP.

### Possible future capabilities - recommendations for later evaluation

These are not confirmed requirements or commitments:

- Broader opportunity-source coverage and more frequent synchronization.
- More advanced application workflow support, including external submission if source integrations and user needs justify it. Student approval remains required.
- Additional profile and application preparation guidance based on validated student needs.
- Expansion of platform availability according to an agreed launch sequence. The long-term vision includes web, iOS, and Android; the MVP platform remains open.
- Additional user groups or institution-facing capabilities, if separately validated.

## 7. Assumptions to validate

The following are assumptions, not confirmed product decisions:

- Students experience opportunity fragmentation and application coordination as significant problems.
- A limited set of reliable sources can provide enough relevant opportunities to make MVP discovery useful.
- Those sources can be accessed, updated, and presented in a permitted and maintainable way.
- Students are willing and able to upload CVs and review extracted profile information.
- Students find profile-to-opportunity matching and its explanations useful and understandable.
- Students want AI assistance for preparation, and can effectively review and correct its drafts.
- Basic application tracking is sufficient for an initial release.

## 8. Requirements

These requirements express the approved product concept and recommended quality expectations. Items labeled **Recommendation** should be validated and refined before they are treated as final acceptance criteria.

### Functional requirements

- **Confirmed:** A student can create and maintain a professional profile.
- **Confirmed:** A student can upload a CV for information extraction.
- **Confirmed:** Before extracted information becomes the official profile, the student can inspect, correct, complete, and confirm it.
- **Confirmed:** The MVP provides functional internship opportunity discovery from a limited, manageable set of reliable sources.
- **Confirmed:** The platform compares opportunities with student profiles and provides explanations for matches.
- **Confirmed:** A student can manage opportunities and track applications.
- **Confirmed:** The AI assistant can help identify missing information and draft application materials.
- **Confirmed:** Any external application submission requires the student's explicit approval.
- **Open:** The MVP platform and launch sequence are not decided. The long-term platform vision includes web, iOS, and Android.
- **Open:** Whether external submission is supported in the MVP, and which destinations or submission methods it would cover.
- **Recommendation:** Preserve the source and relevant opportunity details so students can understand where an opportunity came from and assess its freshness.
- **Recommendation:** Let students review and edit AI-generated application materials before using them.

### Non-functional requirements

The following are **recommendations** to make the product dependable and appropriate for handling student profiles and CVs; they require product and engineering refinement:

- **Privacy and security:** Protect CVs and personal profile information, limit access to what is needed, and explain how information is used and retained.
- **Accuracy and transparency:** Clearly distinguish extracted or AI-generated suggestions from student-confirmed information. Avoid presenting match results as guarantees.
- **Reliability and freshness:** Make opportunity-source failures and last-updated information understandable; avoid silently presenting stale or unavailable data as current.
- **Accessibility and usability:** Make profile review, opportunity discovery, and application tracking understandable and usable across the selected MVP platform(s).
- **Performance:** Keep core flows, especially opportunity discovery and CV review, responsive enough for practical use. Numeric targets remain to be defined.
- **Traceability:** Keep enough records to explain the basis of AI-assisted extraction and matching when users need to review or correct results. Exact logging and retention policies remain open.
- **Resilience:** Handle extraction, matching, and source failures with clear recovery paths rather than losing user-entered work.

## 9. Product risks and limitations

- **CV extraction errors:** CV formats and wording vary. Incorrect extraction could produce a misleading profile; student review and confirmation reduce but do not eliminate this risk.
- **Opportunity coverage and freshness:** A limited set of sources may miss relevant openings. Sources may change format, become unavailable, or provide outdated listings.
- **Source access constraints:** Permission, terms, or technical access may limit which sources can be used or how often they can be checked. The source list and access method are open decisions.
- **Matching quality:** Incomplete profiles or unclear opportunity requirements can lead to poor matches. Explanations improve transparency but do not guarantee fit or selection.
- **AI-generated content:** Drafts may be inaccurate, generic, or unsupported by the student's experience. Content needs student review, and the product must not invent qualifications or experience.
- **Privacy exposure:** CVs and profiles contain personal information. Inadequate access controls, retention practices, or user communication could harm students and reduce trust.
- **External submission reliability:** Submission workflows may fail or behave differently across employers and platforms. Explicit student approval is required, but approval alone does not guarantee successful delivery.
- **Platform scope:** Building and maintaining web, iOS, and Android may exceed a small team's MVP capacity. The MVP platform and rollout sequence remain undecided.
- **Unvalidated demand:** The assumed problems and proposed value have not yet been validated with target students.

## 10. Open product decisions

The concept does not settle the following decisions. They should be resolved through product discovery and feasibility work rather than assumed:

- Which countries, regions, languages, and academic calendars are in scope?
- Which opportunity sources are reliable, permitted, and feasible for the MVP? How often should they be refreshed?
- What platform or platforms will the MVP support, and in what sequence will web, iOS, and Android be introduced?
- What application status model is sufficient for initial tracking?
- Does the MVP only help prepare materials, or does it also support external submission? If submission is included, which channels are in scope and how will approval be captured?
- Which profile fields are required, optional, or student-confirmed?
- How should match relevance and explanation quality be evaluated with students?
- What CV, profile, and AI interaction data will be retained, for how long, and how can students correct or remove it?
- Which success measures will indicate that discovery, matching, preparation, and tracking are useful?
- Are universities, employers, or recruiters intended to become direct users in a later phase?
