# BinDay - Team Design Document

**Course:** DIGT1161 A — Communication & Teamwork in Software Development  
**Team:** Code Lions (Team 4)  
**Members:** Mohamad, Yoni, Navdeep, Remi  
**Term:** Fall 2026  
**Version:** 1.0 (design proposal) · **Date:** December 4, 2026  
**Repository:** [Code Lions](https://github.com/DIGT1161-CodeLions/Code-Lions)  
**Published design:** [GitHub Design Wiki](https://github.com/DIGT1161-CodeLions/Code-Lions/wiki/Design)

## 0. Revision history

| Version | Date | Author(s) | Summary of changes |
|---|---|---|---|
| 0.1 | Oct 26, 2026 | Code Lions | Lab 3: personas, requirements, initial prototype and peer feedback. |
| 0.2 | Fall 2026 | Code Lions | Lab 4: three Figma screens, prototype flow, Kanban selection and team contract updates. |
| 0.3 | Nov 6, 2026 (deadline) | Code Lions | Project proposal: scope, CPS, tools and communication approach. |
| 0.4 | Nov 30–Dec 1, 2026 | Code Lions | Lab 5: collaborative README changes, pull-request review, design source documentation and Wiki publication. See [merged PR history](https://github.com/DIGT1161-CodeLions/Code-Lions/pulls?q=is%3Apr+is%3Amerged). |
| 0.5 | Dec 1, 2026 | Mohamad (theArnaout) | Wiki revision `7a69900`: added architecture, user stories and data/content. |
| 0.6 | Dec 1, 2026 | Mohamad (theArnaout) | Wiki revision `019cb88`: updated Design Markdown. |
| 0.7 | Dec 1, 2026 | Mohamad (theArnaout) | Wiki revision `0c3ad1a`: published risks and constraints. |
| 1.0 | Dec 4, 2026 | Code Lions (pending review) | Consolidated requirements, data model, interface specifications, test plan and milestones. |

[Design Wiki revision history](https://github.com/DIGT1161-CodeLions/Code-Lions/wiki/Design/_history) · [Merged pull requests](https://github.com/DIGT1161-CodeLions/Code-Lions/pulls?q=is%3Apr+is%3Amerged). Version numbers identify document revisions, not software releases.

## 1. Project overview

### 1.1 Executive summary and problem statement

BinDay is a mobile-friendly web application that helps residents remember when to put out garbage, recycling and organic waste. Collection schedules vary by waste type, week and municipality, making it easy for busy residents to miss a pickup. BinDay provides a single place to enter recurring schedules, see the next collection and review upcoming dates. Residents can export a selected pickup to their existing calendar with an evening-before reminder. The MVP avoids dependence on municipal APIs or a dedicated notification server by using manual schedule entry and browser-local storage. This approach provides a realistic, low-cost solution for a four-person student team while supporting future improvements through iterative feedback.

**How might we help busy residents remember the correct bins and collection dates despite changing schedules and limited time?**

### 1.2 Users and context

**Proto-persona - Alex Johnson, 35:** Working homeowner responsible for household chores. Alex primarily uses a smartphone, has limited time to check municipal websites and wants to avoid missed collections. Alex struggles with alternating recycling weeks and holiday changes and prefers a quick reminder the evening before pickup.

| Mini-persona | Needs and implications |
|---|---|
| Busy working parent | Quick next-pickup view and reminders that fit existing routines |
| Jordan, 18, student sharing a rental | Clearly labelled bins and a simple schedule despite unfamiliar local rules |
| Older adult living independently | Readable text, clear controls and minimal setup |

Our design uses fictional personas to represent three primary needs: accurate schedule visibility, clear waste-type identification and timely reminders. The interface must accommodate small screens, varying digital literacy and limited time.

### 1.3 Value proposition and creative problem solving

BinDay turns a resident's collection information into a compact, reusable plan instead of requiring repeated searches through municipal websites. Its distinguishing feature is a simple view of the next pickup combined with calendar export, without requiring an account or home address.

**Clarify:** Collection days and waste types can vary; residents may forget alternating weeks; users can obtain their own municipal schedule; automatic lookup would introduce external data dependencies.

**Ideate:** Native app with push alerts; calendar integration; SMS/email reminders; mobile-friendly website; address-based lookup; customizable reminders; printable calendar.

**Converge:** Choose a mobile-friendly web application with manually entered schedules and calendar export. It directly addresses the primary pain points, can be prototyped and tested with the team's existing skills and avoids the cost and complexity of municipal integrations and messaging infrastructure. Feedback can guide later additions.

### 1.4 Goals and non-goals

| MVP goals | Later / out of scope |
|---|---|
| Manual weekly or biweekly schedule entry | Municipal address lookup and automatic holiday updates |
| Next pickup and chronological upcoming list | Accounts, cloud synchronization and analytics |
| Garbage, recycling and organics labels | Dedicated push, SMS and email notifications |
| Selected pickup calendar export | Native app and recurring bulk calendar export |
| Persistent local schedules | One-time holiday exceptions and flexible alert timing, subject to review |

Schedule editing and deletion are secondary priorities. Residents are responsible for checking municipal schedule changes.

## 2. Requirements

### 2.1 User stories (MoSCoW)

**Epic:** Help residents stay informed about waste collection through accurate schedules and calendar reminders.

| ID | As a… | I want… | So that… | Priority |
|---|---|---|---|---|
| US-01 | Resident | To enter a recurring pickup schedule | I can track collection dates | M |
| US-02 | Busy resident | To see the next pickup immediately | I know when to put bins out | M |
| US-03 | Resident | To see future pickups in order | I can plan ahead | M |
| US-04 | Resident | To identify every waste type for a date | I put out the correct bins | M |
| US-05 | Resident | To export a selected pickup with a reminder | I do not forget collection day | M |
| US-06 | Resident | To edit or remove a schedule | My plan reflects changed information | S |

**Priority key:** M = Must have; S = Should have; C = Could have; W = Won't have in this release.

### 2.2 Acceptance criteria

| Story | Given | When | Then |
|---|---|---|---|
| US-01 | Type, valid start date and frequency are selected | Save is pressed | The schedule appears in the collection plan and persists after reload |
| US-01 | Required input is missing | Save is attempted | A descriptive validation error appears and no invalid schedule is saved |
| US-01 | A biweekly schedule is saved | Future dates are generated | Consecutive occurrences are 14 calendar days apart (7 for weekly) |
| US-02 | Saved schedules exist | Home opens | The nearest pickup on or after today is displayed |
| US-02 | No schedules exist | Home opens | An empty state prompts the user to add a schedule |
| US-03 | Multiple future dates exist | Upcoming opens | Dates appear earliest to latest |
| US-03 | No schedules exist | Upcoming opens | A message prompts the user to add one |
| US-04 | Two waste types share a date | The date is displayed | Both types appear together |
| US-04 | Any pickup is displayed | The user reads its details | Each waste type has a text label, not just a colour or icon |
| US-05 | A pickup and evening-before option are selected | Add to Calendar is pressed | An event file is generated for that pickup with a previous-evening reminder |
| US-05 | The event is imported into a compatible calendar | Event details are reviewed | Date and waste types match the selected pickup; the user can verify the alert |
| US-06 | A saved schedule exists | Its date or frequency is edited | Future dates are recalculated and changes persist |
| US-06 | A schedule exists | Deletion is confirmed | Its future occurrences disappear without removing unrelated schedules |

### 2.3 Assumptions, constraints and quality requirements

- Users enter accurate dates from their municipality and check for exceptions themselves.
- A modern browser with storage enabled is needed; clearing browser data can remove saved schedules. No cross-device synchronization is promised.
- Calendar import and alert delivery depend on the user's calendar and device settings.
- Performance target: load schedules within three seconds under normal conditions.
- Core flows must support mobile and desktop layouts, keyboard operation and accessible names. Aim for WCAG 2.1 AA contrast and at least 44 × 44 px touch targets.
- The app must not require a home address, name, email or phone number. Use sample data for testing.

## 3. Figma design

### 3.1 Links

- [Design file](https://www.figma.com/design/HEbHBnympm4U08rTcEwFtE/DIGT-1161---Prototype?node-id=0-1)
- [Interactive prototype](https://www.figma.com/proto/HEbHBnympm4U08rTcEwFtE/DIGT-1161---Prototype?node-id=3-760&page-id=0%3A1&starting-point-node-id=3%3A760)

### 3.2 Screen inventory

| ID | Screen | Purpose | Status | Design reference |
|---|---|---|---|---|
| S-01 | Home | Next pickup, saved plan and navigation | Existing prototype | [Figma](https://www.figma.com/design/HEbHBnympm4U08rTcEwFtE/DIGT-1161---Prototype?node-id=0-1) |
| S-02 | Add schedule | Select type, date and frequency; preview and save | Existing prototype | Same design file |
| S-03 | Upcoming pickups | Select a pickup and export it to calendar | Existing prototype | Same design file |
| S-04 | Edit schedule | Update or delete an existing schedule | Planned (Should-have) | Not yet designed |

### 3.3 Existing prototype screenshots

The three primary screens from our Lab 4 Figma prototype illustrate the schedule creation and calendar export flows using sample collection dates.

| Home (S-01) | Add schedule (S-02) | Upcoming (S-03) |
|---|---|---|
| ![Home screen](https://raw.githubusercontent.com/DIGT1161-CodeLions/Code-Lions/main/docs/design/design/images/home.png) | !![Add schedule screen](https://raw.githubusercontent.com/DIGT1161-CodeLions/Code-Lions/main/docs/design/design/images/add-schedule.png) | ![Upcoming pickups screen](https://raw.githubusercontent.com/DIGT1161-CodeLions/Code-Lions/main/docs/design/design/images/upcoming.png) |

### 3.4 User flows

```mermaid
flowchart LR
    H[Home] --> A[Add schedule]
    A --> T[Select type, date and frequency]
    T --> P[Review recurrence preview]
    P --> V{Valid inputs?}
    V -->|No| T
    V -->|Yes| S[Save locally]
    S --> U[Upcoming pickups]
    H --> U
    U --> C[Select pickup and review reminder]
    C --> E[Export calendar file]
    E --> I[Import into user calendar]
```

| Flow | Success criteria |
|---|---|
| Add schedule | User can choose a type, date and frequency; preview shows correct recurrence; schedule is saved |
| Review pickups | User can identify the nearest date and all bins for that date without assistance |
| Export reminder | User selects one pickup, sees event details, exports the file and understands that import is still required |
| Edit (planned) | User can change or delete a schedule and see updated dates |

### 3.5 Accessibility in design

The existing screens use text with waste icons, a consistent bottom navigation bar, prominent actions and visible selected options. Planned refinements include visible keyboard focus, contrast verification, programmatic form labels, descriptive errors and a consistent reading order. Additional empty, error and success states are planned for implementation.

## 4. Information architecture and data

### 4.1 Navigation

```mermaid
flowchart TD
    App[BinDay] --> Home[Home / collection plan]
    App --> Add[Add schedule]
    App --> Upcoming[Upcoming pickups]
    Upcoming --> Export[Calendar export]
    Upcoming -. planned .-> Edit[Edit schedules]
```

The three primary screens share persistent navigation. The calendar export controls belong to Upcoming rather than a separate account or settings area.

### 4.2 Data and content model

BinDay stores collection schedules locally. Upcoming occurrences and calendar events are derived on demand.

| Entity | Fields | Storage / purpose |
|---|---|---|
| CollectionSchedule | id: string; wasteType: garbage / recycling / organics; startDate: YYYY-MM-DD; frequency: weekly / biweekly | Persisted in browser localStorage |
| PickupOccurrence | date: YYYY-MM-DD; wasteTypes: list; scheduleIds: list | Calculated from one or more schedules, grouped by date |
| CalendarEvent | uid: string; title: string; pickupDate: YYYY-MM-DD; reminderDateTime: local date/time, optional | Generated for selected occurrence and exported as .ics |
| ScheduleAdjustment (future) | scheduleId; originalDate; replacementDate | Proposed extension for one-time changes; not required for MVP |

One browser may contain many schedules; each schedule generates many pickup occurrences. Several schedules can contribute to one grouped date. Each export corresponds to one selected pickup. No user account, location table, notification delivery log or interaction log is required.

**Data flow:** Validate input → save schedule locally → calculate future occurrences using calendar-day increments → group and sort dates → display next and upcoming pickups → generate calendar file from selected pickup.

**Privacy:** Do not collect home addresses or contact information for the MVP. Local storage is not a secure vault; do not place sensitive information in it. Editing or deleting a local schedule will not update calendar events already imported elsewhere. The MVP will not include application-level tracking. Hosting infrastructure may maintain its own operational logs.

## 5. UI specifications

### 5.1 Layouts per screen

| Screen | Layout and controls |
|---|---|
| Home | Header, next-pickup card, primary Add a schedule button, secondary Upcoming button, saved plan list and bottom navigation |
| Add schedule | Header, three labelled waste-type options, start-date input, weekly/biweekly selector, recurrence preview, save button and explanatory text |
| Upcoming | Chronological pickup cards, selected pickup details, evening-before reminder option, calendar export action and planned edit action |

The existing prototype is mobile-first. Proposed implementation targets: 16 px outer padding, 8–16 px component gaps, a single column on narrow screens and a centered content area on desktop (approximately 640 px maximum). At 768 px and above, spacing may increase without changing the reading order.

### 5.2 Style guide

The prototype uses a green primary action colour, light neutral backgrounds, dark text and subtle green selected states. The following design tokens define the proposed implementation palette.

| Token | Proposed value | Role |
|---|---|---|
| Primary | #315E4B | Main actions |
| Background | #F5F5EF | Page background |
| Surface | #FFFFFF | Cards and inputs |
| Selected | #E6EFE7 | Selected cards and tabs |
| Text | #202C25 | Primary text |
| Muted | #59665E | Secondary text |
| Error | #B42318 | Error text and indicator |

Typography: proposed system sans-serif, 24 px page titles, 18 px section titles, 16 px body and controls, 14 px secondary text, with approximately 1.5 body line-height. Use consistent waste, calendar, add and home icons with visible text or accessible names.

| Component | States |
|---|---|
| Primary button | Default, hover, focus, pressed, disabled |
| Waste-type tile / frequency selector | Default, selected, focus, disabled |
| Date field | Empty, filled, focus, invalid |
| Pickup card | Default, selected, focus |
| Alert | Informational, success, error |
| Navigation item | Current, inactive, focus |

## 6. Interaction design

| Situation | Proposed behavior and microcopy |
|---|---|
| First use / empty schedule | “No schedules yet. Add a schedule to get started.” |
| Missing input | “Choose a collection type, start date and repeat frequency.” Focus first invalid field. |
| Saving | Prevent duplicate submission while saving; show short progress indication if needed. |
| Save succeeds | “Schedule saved in BinDay. Calendar reminders must be added separately.” |
| Storage unavailable | “We couldn't save your schedule. Check browser storage settings and try again.” Retain entered values. |
| Export ready | “Calendar file ready. Open it in your calendar and confirm the reminder.” Do not claim import succeeded. |
| Export fails | “Couldn't create the calendar file. Try again.” |
| Edit / delete (planned) | Confirm deletion; explain that already imported calendar events must be updated separately. |

Tab navigation follows screen reading order; Enter or Space activates buttons as appropriate; selected controls expose their state; errors are associated with their fields and announced to assistive technology. Use text labels for all meaningful icons and keep focus visible.

## 7. System overview

### 7.1 Architecture and feasibility

| Technology | Purpose |
|---|---|
| React | Component-based UI |
| TypeScript | Typed data and application logic |
| Vite | Development/build tooling |
| Tailwind CSS | Responsive styles |
| localStorage | Browser-local schedule persistence |
| Vercel | Proposed static hosting |
| GitHub | Version control, documentation and collaboration |

```mermaid
flowchart TD
    U[Resident] --> UI[React interface]
    UI --> SM[Schedule manager and validation]
    SM <--> LS[Browser localStorage]
    SM --> DC[Date calculator]
    DC --> VIEW[Next and upcoming pickups]
    VIEW --> EX[Calendar file generator]
    EX --> CAL[External calendar app]
    UI -. planned .-> EDIT[Edit / delete]
    EDIT --> SM
```

Use calendar dates rather than fixed millisecond intervals to avoid recurrence errors across daylight-saving changes. One date-calculation function should serve both the pickup views and export. A compatible calendar file can contain an all-day event and an optional previous-evening alarm; compatibility and time-zone behavior must be tested before release. No dedicated backend or municipal API is required for the core flow. This makes the design feasible within the course timeline and reduces operational costs.

| Component | Responsibility |
|---|---|
| Home / Upcoming | Display derived schedule information |
| Schedule form | Collect and validate inputs |
| Schedule manager | Create, persist and, when implemented, edit/remove schedules |
| Date calculator | Generate, group and sort weekly/biweekly occurrences |
| Calendar exporter | Generate selected pickup event file |
| Shared navigation | Consistent movement between screens |

### 7.2 External services

| Service | Purpose | Authentication |
|---|---|---|
| Vercel | Host proposed static site | Team deployment account; no resident login |
| Calendar app (e.g., Apple Calendar or Google Calendar) | User imports event and manages alerts | Managed by user; no BinDay API authentication |
| GitHub | Team development and documentation | Team member accounts |

## 8. GitHub workflow and collaboration

### 8.1 Repository and workflow

- [Repository](https://github.com/DIGT1161-CodeLions/Code-Lions) · default branch: `main`.
- [Design sources](https://github.com/DIGT1161-CodeLions/Code-Lions/tree/main/docs/design) · [Design Wiki](https://github.com/DIGT1161-CodeLions/Code-Lions/wiki/Design).
- [Merged pull requests](https://github.com/DIGT1161-CodeLions/Code-Lions/pulls?q=is%3Apr+is%3Amerged) · [Issues](https://github.com/DIGT1161-CodeLions/Code-Lions/issues).
- Pull latest main, create a focused feature/docs branch, commit, push, open a PR and request teammate review. Resolve feedback, merge after approval, delete the branch and pull updated main.
- Link development PRs to their issues; use feature, bug and docs labels. Aim for small, focused changes (under 200 lines where practical).
- PR checklist: clear description; acceptance criteria checked; relevant tests/lint pass where configured; screenshots for UI changes; documentation updated; reviewer approval.

### 8.2 Team roles and communication

| Member | Responsibility documented in Lab 4 | Proposed next ownership |
|---|---|---|
| Yoni | Coordinator, meetings and Kanban board | Milestones, task assignments and progress tracking |
| Mohamad | Documentation and Figma prototype | UI specifications, frontend design and documentation |
| Navdeep | QA / reviewer | Functional and usability test coordination |
| Remi | Development / technical lead | Schedule logic, persistence and technical integration |

Roles may rotate based on availability. All members contribute to reviews and decisions.

The team uses Agile Kanban because members have differing schedules and need flexible task ownership. GitHub Projects tracks To Do, In Progress, In Review and Done, with one active task per member as the usual work-in-progress limit. Weekly Friday 3 PM check-ins cover progress, blockers and priorities. Microsoft Teams and Discord support communication, with an expected response within 24 hours. Major decisions use discussion and majority vote; smaller decisions may use polls. Conflicts are resolved through respectful discussion and escalated to the instructor if needed. Work is marked Done after review and relevant checks.

## 9. Testing plan

### 9.1 Usability checks

**Existing evidence (Lab 3):** A peer was asked to create a garbage schedule, find the next pickup and add a calendar reminder. Selecting type/frequency and finding dates were straightforward. The peer was unsure whether saving also created calendar reminders, whether export covered one or all pickups, and whether calendar import had succeeded. Planned improvements were clearer save messaging, clearer single-pickup export language and renaming the Add tab to Schedule. Lab 4 screenshots already show explanatory text distinguishing local saving and calendar export; the tab still reads Add.

**Planned validation:** Three participants will independently complete the following tasks using the prototype. We will record completion, time, assistance and observations.

| Task | Proposed success criterion |
|---|---|
| Add a biweekly recycling schedule | Select correct waste type, date and frequency without help |
| Find the next pickup and identify bins | Correctly name the date and all waste types within 30 seconds |
| Export a selected pickup | Identify that one pickup is exported and a calendar import is required |

| Participant | Tasks completed | Time / assistance | Observations |
|---|---|---|---|
| P1 | Pending | Pending | Pending |
| P2 | Pending | Pending | Pending |
| P3 | Pending | Pending | Pending |

We will use fictional schedules, avoid collecting unnecessary personal data and obtain participant agreement before recording feedback. Findings will be reviewed as a team and tracked through GitHub issues.

### 9.2 Functional checks (planned; not executed)

| Case | Story | Steps | Expected result |
|---|---|---|---|
| TC-01 | US-01 | Save weekly garbage starting Jan 7, 2027; reload | Jan 7, 14, 21 occurrences; schedule persists |
| TC-02 | US-01 | Save biweekly recycling starting Jan 7 | Jan 7, 21, Feb 4 occurrences |
| TC-03 | US-01 | Attempt save without a date | Validation error; no new record |
| TC-04 | US-02 | Set reference date Jan 8 with weekly garbage starting Jan 7 | Next pickup is Jan 14 |
| TC-05 | US-03 | Open upcoming with dates entered out of order | Chronological order |
| TC-06 | US-03 | Open without schedules | Helpful empty state |
| TC-07 | US-04 | Schedule garbage and recycling for same date | Both types shown on one date |
| TC-08 | US-05 | Export Jan 7 pickup with evening-before option | Correct all-day event and Jan 6 evening alarm in file |
| TC-09 | US-05 | Import file into target calendar | Correct date/types; verify alert behavior and document differences |
| TC-10 | US-06 | Edit/delete a saved schedule (once implemented) | Future occurrences update; unrelated schedules remain |
| TC-11 | US-01/03 | Generate recurrence across year boundary and DST transition | Correct local calendar dates |
| TC-12 | US-01 | Simulate storage failure | Clear error; input retained |
| TC-13 | All | Use narrow mobile viewport, keyboard and screen reader | Core actions available; no clipped labels; focus and names understandable |

## 10. Accessibility and inclusion

Use semantic controls, visible focus, accessible form labels, error descriptions and alternative text for meaningful images. Waste type must never be communicated by colour alone. Aim for 4.5:1 contrast for normal text and 3:1 for large text and applicable interface boundaries, with verification during implementation. Support keyboard-only navigation and browser zoom without losing core functionality. Prefer simple, inclusive language and avoid requiring technical knowledge or location information. Accessibility will be verified during implementation and testing.

## 11. Risks and mitigations

| Risk | Likelihood | Impact | Mitigation | Proposed owner |
|---|---|---|---|---|
| Wrong start date / alternating week | Medium | High | Recurrence preview and date tests | Remi |
| Holiday changes invalidate manual schedule | High | High | Clear municipal-check notice; prioritize manual edits | Remi |
| Calendar import ignores alarm | Medium | High | Test supported calendars and explain verification | Navdeep |
| Imported events become outdated after edits | Medium | Medium | Explain how to replace old calendar entries | Mohamad |
| Browser data cleared | Medium | Medium | Disclose local storage limitations | Remi |
| Small controls or unclear labels | Medium | Medium | Mobile and accessibility checks | Mohamad / Navdeep |
| Scope creep or missed deadlines | Medium | High | MoSCoW, WIP limits, weekly review and internal deadlines | Yoni |
| Merge conflicts / inconsistent documentation | Medium | Medium | Small PRs, peer review and pull before new work | All |

## 12. Milestones and schedule

The project schedule combines official course deadlines with proposed internal milestones and task ownership.

| Date | Milestone | Deliverable | Proposed owner |
|---|---|---|---|
| Dec 4, 2026 | Design proposal (official) | Reviewed Wiki, requirements and Figma baseline | All |
| Jan 10, 2027 | Internal setup | Scaffold app, issues and data model | Yoni / Mohamad |
| Jan 23, 2027 | Internal core build | Schedule entry, persistence, date calculation and pickup views | Remi / Mohamad |
| Jan 30, 2027 | Update 1 (official) | Feature progress, tested increment and release documentation | All |
| Feb 19, 2027 | Internal reminder integration | Calendar export, responsive refinements and compatibility tests | Remi / Navdeep / Yoni |
| Feb 26, 2027 | Update 2 (official) | Reviewed feature release, testing and progress update | All |
| Mar 19, 2027 | Internal validation | Usability checks, accessibility and fixes; schedule editing if capacity permits | Navdeep / All |
| Mar 28, 2027 | Internal documentation freeze | User/developer docs and demo preparation | Mohamad / All |
| Apr 4, 2027 | Final submission (official) | Completed project and Wiki documentation | All |
| Apr 5 or 7, 2027 | Presentation (official dates) | Demo and teamwork reflection; assigned slot to be confirmed | All |

## 13. Submission checklist

| Deliverable | Status |
|---|---|
| Project overview, personas and CPS | Documented |
| User stories and acceptance criteria | Documented |
| Figma design and prototype links | Included |
| Primary screen screenshots | Three included; additional state screenshots pending |
| Screen inventory, user flows and navigation | Documented |
| Style guide and interaction states | Proposed specifications documented |
| GitHub repository and collaboration history | Linked |
| Usability and functional checks | Initial peer feedback documented; further testing planned |
| Accessibility, risks and timeline | Documented |

## Appendix

### A. Glossary

MVP: minimum viable product. MoSCoW: Must, Should, Could, Won't. CPS: creative problem solving. PR: pull request. ICS: calendar event file format. WIP: work in progress.

### B. AI assistance disclosure

ChatGPT was used to consolidate the team's existing proposal, labs and Wiki documentation and to identify inconsistencies.

### C. References

- Code Lions, Lab 3 — Team Requirements Packet (October 26, 2026).
- Code Lions, Lab 4 — Figma Prototyping and Choosing a Development Method.
- Code Lions, Team Project Proposal (November 2026).
- [Code Lions Design Wiki](https://github.com/DIGT1161-CodeLions/Code-Lions/wiki/Design) (existing baseline reviewed December 4, 2026).
- DIGT1161 Sample Design Document Template and Design Proposal Grading Rubric.
- DIGT1161 course project requirements and milestone schedule.
