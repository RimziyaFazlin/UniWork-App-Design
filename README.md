# UniWork — Part-Time Job Platform for University Students

UniWork is a mobile ecosystem designed to help university students securely find local gigs, tutoring roles, and micro-internships that align with their lecture schedules. 

This repository covers the comprehensive UI/UX user journeys alongside a Quality Assurance (QA) analytical testing breakdown.

## 🔗 Interactive Prototype Link
* [Click here to open the interactive Figma Prototype](https://www.figma.com/design/oix42kUniQG7fnPaW0g8E6/UniWork?node-id=0-1&t=bOVFV9ThPFw1WZg9-1)

---

## 🎨 Part 1: UI/UX & User-Centric Design Focus
* **Onboarding & Verification Flow:** Designed a step-by-step account setup utilizing academic emails and student ID verification fields to keep the ecosystem exclusive and trusted.
* **Job Discovery Dashboard:** Built an intuitive home layout with quick-filters categorized by gig types (Tutoring, Data Entry, Event Crew) and clear rate displays.
* **Clean Layout Architecture:** Leveraged consistent card components, clear visual hierarchies, and standard touch targets to maximize mobile accessibility.

---

## 🔍 Part 2: QA & Functional Testing Strategy
As a QA Analyst evaluating this platform, the following test scenarios and edge-cases were prioritized during design validation:

* **Authentication & Guardrails (Sign Up):** Validated form input constraints to ensure the "Create Account" button remains disabled unless valid formatting (e.g., matching `@kln.ac.lk` university domain structures) is registered.
* **Workflow & Status Continuity:** Traced the "My Applications" lifecycle states (Active, Interviews, Completed) to guarantee user dashboard metrics accurately increment or decrement based on backend database actions.
* **Boundary Value Analysis (Profile Setup):** Verified form fields for error-handling triggers when input lengths are exceeded or special characters are improperly injected into name fields.
* **Responsive Layout Auditing:** Inspected component constraints across varying screen dimensions to verify elements like long job descriptions do not overlap or break layout alignments.
