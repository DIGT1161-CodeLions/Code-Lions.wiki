# BinDay Design Document

This page brings together the reviewed design documentation for BinDay. The source files are maintained in the [repository](https://github.com/DIGT1161-CodeLions/Code-Lions/tree/main/docs/design).

## Contents

| Section | Focus |
| --- | --- |
| [1. User Stories & Acceptance](#user-stories--acceptance) | User needs and acceptance criteria |
| [2. Architecture & Components](#architecture--components) | Technology, components and data flow |
| [3. Data & Content](#data--content) | Data fields, relationships and privacy |
| [4. Risks & Constraints](#risks--constraints) | Project limitations and risks |

---

## User Stories & Acceptance

### Context

BinDay is a mobile-friendly web application
designed to help residents keep track of their garbage, recycling,
and organic waste collection schedules. The primary users are
residents who have difficulty remembering collection dates or which
bins to put out. This section outlines the main user stories and
the acceptance criteria that will be used to determine whether
each feature works as intended.

### Epic

Help residents stay informed about upcoming garbage collection
days through accurate collection schedules and timely reminders.

### User Story 1: Add a Collection Schedule

As a resident, I want to enter my collection schedule so that
I can keep track of upcoming pickup dates.

**Acceptance Criteria:**

- Given I am on the Add Schedule screen, when I select a
  collection type, start date, and repeat frequency and save
  the schedule, then it appears in my collection plan.
- Given I have not entered all the required information,
  when I attempt to save the schedule, then the application
  displays a validation message.
- Given I have saved a recurring collection schedule,
  when upcoming dates are generated, then they follow
  the selected repeat frequency.

### User Story 2: View Upcoming Collection Dates

As a resident, I want to view upcoming collection dates
so that I can plan ahead.

**Acceptance Criteria:**

- Given I have saved a collection schedule, when I open
  the Upcoming Pickups screen, then I can view my upcoming
  collection dates.
- Given I have multiple collection dates, when I view
  upcoming pickups, then the dates are displayed in
  chronological order.
- Given I have not added any collection schedules, when
  I open the Upcoming Pickups screen, then I am informed
  that no schedules have been added.

### User Story 3: Identify Collection Types

As a resident, I want to see which bins are collected on
a specific day so that I know which bins to put out.

**Acceptance Criteria:**

- Given I have saved collection schedules, when I view
  an upcoming pickup date, then the corresponding
  collection type is clearly displayed.
- Given multiple collection types are scheduled for the
  same day, when I view that date, then all applicable
  collection types are displayed.
- Given I am viewing the collection schedule, when
  different collection types are displayed, then I can
  easily distinguish between garbage, recycling,
  and organic waste.

### User Story 4: Add a Calendar Reminder

As a resident, I want to receive a reminder before
collection day so that I do not forget to put my bins out.

**Acceptance Criteria:**

- Given I am viewing upcoming pickups, when I select
  a collection date and choose Add to Calendar, then
  I can review the event and reminder details.
- Given I select an evening-before reminder, when I
  export the calendar event, then the exported file
  includes a reminder for the previous evening.
- Given I export a collection event, when I import it
  into a compatible calendar application, then the
  correct collection date and collection type are displayed.

### Non-Functional Acceptance Criteria

- The application must be usable on both mobile and
  desktop devices.
- Collection schedules should load within 3 seconds
  under normal network conditions.
- Text, icons, and controls must be clear and easy to use.
- The application should support screen readers.
- Recurring collection dates must be calculated accurately.
- Users must not be required to provide their home address
  to create a collection schedule.

### Decisions

- The MVP will focus on manually entered collection
  schedules rather than automatic address-based lookup.
- Calendar event export will be used to support collection
  reminders.
- Garbage, recycling, and organic waste will be the
  primary collection types supported.
- Automatic municipal schedule retrieval and SMS
  notifications will be considered for future versions.

### Next Steps

- [ ] Review and finalize user stories
- [ ] Create wireframes based on the user stories
- [ ] Convert user stories into development tasks
- [ ] Create test cases based on the acceptance criteria


[Back to contents](#contents)

---

## Architecture & Components

### Context

BinDay is a mobile-friendly web application designed to help residents manage their garbage, recycling, and organic waste collection schedules. The architecture prioritizes simplicity, accessibility, and maintainability while minimizing external dependencies for the MVP.

The application allows users to manually configure collection schedules, view upcoming pickups, and export collection reminders to their existing calendar application.

### Technology Stack

| Technology | Purpose |
| --- | --- |
| React | Component-based user interface |
| TypeScript | Type safety and application logic |
| Vite | Development and build tooling |
| Tailwind CSS | Responsive styling |
| localStorage | Persistent collection schedule storage |
| Vercel | Application hosting |
| GitHub | Version control and team collaboration |

### System Architecture

BinDay will use a proposed client-side architecture for the MVP. Collection schedules will be processed and stored locally in the user's browser without requiring a dedicated backend or database.

Users will manually configure their collection schedules, with the option to associate them with a location if needed. Collection dates can be adjusted manually when holidays or other disruptions affect regular schedules.

Calendar reminders will be handled by the user's existing calendar application rather than a dedicated notification service.

```mermaid
flowchart TD
    A[User] --> B[React User Interface]
    B --> C[Schedule Management]
    C <--> D[Local Storage]
    C --> E[Pickup Date Calculation]
    E --> F[Upcoming Pickups]
    F --> G[Calendar Export]
    G --> H[User Calendar]
    B --> I[Schedule Adjustment]
    I --> C
```

### Application Components

| Component | Responsibility |
| --- | --- |
| Home | Display the next scheduled collection |
| Add Schedule | Accept collection type, starting date, frequency, and optional location |
| Upcoming Pickups | Display future collection dates chronologically |
| Schedule Manager | Validate, create, update, and remove collection schedules |
| Date Calculator | Calculate recurring weekly and biweekly collection dates |
| Schedule Adjustment | Allow users to manually adjust collection dates affected by holidays or other changes |
| Calendar Export | Generate calendar events with collection reminders |
| Navigation | Provide consistent navigation between screens |

### Data Flow

1. The user enters their collection schedule and optional location information.
2. The application validates and stores the schedule locally.
3. The date calculator determines upcoming collection dates.
4. The user can manually adjust collection dates when necessary.
5. The interface displays the next and upcoming pickups.
6. The user exports a selected pickup to their calendar.
7. The user's calendar application handles reminder delivery.

### Data Storage and Privacy

The MVP will use browser localStorage to retain collection schedules between sessions. This approach reduces implementation complexity and avoids the need for centralized storage of personal information.

Personal information such as names, email addresses, and phone numbers will not be required for the core functionality. Users should be able to modify or remove their stored collection schedules.

A limitation of local storage is that collection schedules may be lost if browser data is cleared and will not automatically synchronize across devices.

### Future Considerations

The following features may be considered in future iterations beyond the initial MVP:

- Municipal address lookup and automatic schedule retrieval.
- Automatic holiday schedule adjustments.
- User accounts and authentication.
- Push notifications, SMS, and email reminders.
- Notification delivery tracking.
- Cloud storage and synchronization across devices.
- Usage analytics and interaction logging.
- Progressive Web App support for a more native-like experience.

### Decisions

The following design decisions are proposed for the MVP:

- Use a mobile-friendly, component-based web architecture to support different screen sizes.
- Avoid municipal API dependencies to reduce external dependencies and development complexity.
- Use manual schedule entry and calendar integration to deliver the core functionality.
- Use browser localStorage instead of a dedicated backend database for the initial implementation.
- Delegate reminder delivery to the user's existing calendar application.
- Defer authentication, dedicated notification services, and analytics infrastructure until required by the project scope.

**Owner:** Code Lions development team

**Date:** November 30, 2026

### Next Steps

- [ ] Confirm the technology stack and architecture with the team.
- [ ] Define reusable interface components based on the existing prototypes.
- [ ] Finalize the collection schedule data structure.
- [ ] Implement and test recurring collection date calculations.
- [ ] Implement persistent schedule storage and manual schedule adjustments.
- [ ] Validate calendar export and reminder functionality.
- [ ] Test responsiveness and accessibility across mobile and desktop devices.

**Owners and due dates:** To be confirmed during the next team planning session.


[Back to contents](#contents)

---


# Data Content Document for BinDay

## Context

This document outlines the data content requirements for BinDay, which aims to assist residents in tracking their garbage, recycling, and organic waste collection schedules effectively.

The data requirements are divided into two categories: the minimum viable product (MVP) and future development. The MVP uses a lightweight client-side architecture with browser localStorage, while future iterations may introduce user accounts, centralized storage, municipal data integration, and automated notification services.

## Content

### MVP Data Specifications

#### Collection Schedule Data

- **Schedule ID**: Unique identifier for each saved collection schedule.
- **Collection Type**: Type of waste (Garbage, Recycling, Organic).
- **Start Date**: The initial collection date selected by the user.
- **Frequency**: Weekly or biweekly collection.
- **Location**: Optional location label associated with the collection schedule.

#### Pickup Occurrence Data

- **Schedule ID**: Reference to the associated collection schedule.
- **Pickup Date**: Calculated date of the upcoming collection.
- **Collection Type**: Type of waste being collected.

Upcoming pickup occurrences are calculated dynamically from saved collection schedules rather than stored as separate records.

#### Calendar Event Data

- **Event Title**: Description of the scheduled waste collection.
- **Event Date**: Scheduled collection date.
- **Reminder Time**: Time at which the reminder should occur.
- **Event Description**: Additional information about the collection.

Calendar events are generated on demand and exported as calendar files (.ics). Reminder delivery is handled by the user's calendar application.

### MVP Data Relationships

- Each collection schedule can generate multiple recurring pickup occurrences.
- Multiple collection types can be scheduled for the same date.
- Each pickup occurrence is associated with an existing collection schedule.
- Each selected pickup occurrence can generate a calendar event.
- Collection schedules are stored locally without requiring a user account.

### MVP Data Flow

1. The user enters their collection type, start date, and collection frequency.
2. The application validates the entered information.
3. The collection schedule is saved in browser localStorage.
4. The application calculates upcoming collection dates based on the selected frequency.
5. Upcoming pickups are displayed on the Home and Upcoming Pickups screens.
6. The user can edit or remove saved collection schedules.
7. The user can export selected pickups to an external calendar application.
8. The calendar application manages and delivers collection reminders.

### MVP Data Security and Privacy

- Collection schedules are stored locally in the user's browser.
- Personal information such as names, email addresses, phone numbers, and residential addresses is not required.
- Users can manage and delete their saved collection schedules.
- No centralized database or interaction tracking is required.
- Saved collection schedules may be lost if the user clears their browser data.
- Fictional data will be used during development and testing.

## Future Data Requirements

The following data specifications represent potential extensions to BinDay beyond the MVP. These features may be introduced in later iterations if the application expands to include user accounts, centralized data storage, municipal data integration, and dedicated notification services.

### Future Data Specifications

#### User Information

- **User ID**: Unique identifier for each user (e.g., UUID).
- **Name**: Full name of the user.
- **Email**: User's email address for notifications.
- **Phone Number**: Optional contact number.
- **Address**: User's residential address to determine collection schedules.
- **User Preferences**:
  - Preferred notification method (SMS, Email, Push notifications).
  - Frequency of reminders (1 day before, 2 days before, etc.).

#### Collection Schedule Data

- **Location ID**: Unique identifier for each location associated with a collection schedule.
- **Collection Type**: Type of waste (Garbage, Recycling, Organic).
- **Pickup Days**: Array of days of the week when collection occurs (e.g., ["Monday", "Thursday"]).
- **Collection Time**: The time frame in which collection occurs (e.g., "6:00 AM - 8:00 AM").
- **Holidays**: Array of public holidays that may affect collection schedules.
- **Schedule Adjustments**: Changes to collection dates resulting from holidays or service disruptions.

#### Notification Data

- **Notification ID**: Unique identifier for each notification sent.
- **User ID**: Reference to the user to whom the notification is sent.
- **Notification Type**: Type of notification (Reminder, Alert).
- **Date/Time Sent**: Timestamp for when the notification was sent.
- **Message Content**: The content of the notification message.
- **Status**: Status of the notification (Sent, Delivered, Failed).

#### Interaction Log

- **Log ID**: Unique identifier for each interaction record.
- **User ID**: Reference to the user interacting with the application.
- **Interaction Type**: Type of interaction (Scheduled pickup view, Reminder setup, etc.).
- **Timestamp**: Date and time of the interaction.
- **Device Used**: Device used for interaction (Mobile, Desktop).

### Future Data Relationships

- Each user can have multiple collection schedules based on their address and the collection types they wish to track.
- Each notification is linked to a specific user, ensuring personalized communication.
- Collection schedules can be associated with municipal locations and collection zones.
- Interaction logs may be associated with user accounts to improve user experience and evaluate application performance, subject to privacy requirements.

### Future Data Flow

1. The user registers and provides the necessary account information and address.
2. The user configures their preferred collection types and notification preferences.
3. The application retrieves collection data based on the user's address.
4. Collection schedules are updated to reflect municipal changes and holiday adjustments.
5. The application generates and sends notifications according to the user's schedule and preferences.
6. Relevant interactions and notification delivery information may be recorded for analysis and improvements, subject to user consent and applicable privacy requirements.

### Future Data Security and Privacy

- Personal user data must be securely stored and handled in accordance with applicable data protection regulations.
- Users will be given options to control their data, including account deletion and data export.
- Personal information will only be collected when necessary to support application functionality.
- Authentication and access controls will be implemented to protect user accounts.
- Analytics and interaction tracking will be subject to appropriate consent and privacy controls.

## Decisions

- The MVP will use browser localStorage for data persistence.
- Collection schedules will be entered manually by users.
- Upcoming pickup dates will be calculated dynamically based on the selected collection frequency.
- Calendar events will be exported to external calendar applications.
- User accounts and personal information are not required for the MVP.
- Municipal address lookup, automatic holiday adjustments, dedicated notification services, centralized storage, and analytics are deferred to future iterations.
- Future data specifications will be retained to support potential expansion of the application.

## Next Steps

### MVP Implementation

- [ ] Define TypeScript interfaces for collection schedules and pickup occurrences.
- [ ] Implement localStorage persistence for collection schedules.
- [ ] Implement weekly and biweekly collection date calculations.
- [ ] Implement schedule input validation, editing, and deletion.
- [ ] Implement calendar event generation and export.
- [ ] Validate data handling against user stories and acceptance criteria.
- [ ] Test schedule persistence and data accuracy.

### Future Development

- [ ] Review and confirm additional data fields and relationships.
- [ ] Evaluate municipal collection schedule data sources and update processes.
- [ ] Review automated notification requirements.
- [ ] Evaluate centralized storage and authentication requirements.
- [ ] Review privacy and data protection requirements before collecting personal information.

[Back to contents](#contents)

---

## Risks & Constraints

### Context

BinDay helps residents track garbage, recycling, and organic waste pickups through a mobile-friendly web application. Residents enter their collection schedules, review upcoming pickups, and export reminders to an existing calendar application.

### Project Risks

#### Schedule Accuracy

- **Incorrect starting date**: A resident can select the correct weekday but the wrong week for a biweekly pickup. Show the next few pickup dates before the resident saves the schedule.
- **Holiday and service changes**: A manually configured schedule can become outdated when a municipality moves a pickup. Make schedules easy to edit and tell residents to check their municipality’s calendar for exceptions.

#### Calendar Export and Reminders

- **Outdated calendar entries**: If a resident imports a calendar file and later edits the schedule in BinDay, the imported reminders may still show the original dates. Explain how to replace old entries when exporting an updated schedule.
- **Missed alerts**: An event may appear on the correct date without triggering a reminder if the calendar app ignores the exported alert or device notifications are disabled. Test the export with supported calendar apps and explain how residents can verify an alert after import.

#### Usability and Accessibility

- **Confusion between waste types**: Residents may misread a pickup list if garbage, recycling, and organic waste are distinguished only by colour. Include a text label for each waste type wherever pickups appear.
- **Mobile entry errors**: Small controls or truncated dates can make it easy to select the wrong pickup day. Test the schedule form on narrow screens and show the full weekday and date in the confirmation.

### Project Constraints

- **Manual configuration**: Residents must be able to set up and maintain schedules using their local collection information. The core workflow must work without a municipal data feed.
- **Calendar-based reminders**: BinDay must support exporting reminders to an existing calendar application. After import, alert delivery depends on the calendar application and device settings.
- **Mobile accessibility**: Schedule entry, pickup review, and calendar export must be usable on small screens and with a keyboard or screen reader.
- **Simplicity and maintainability**: Keep external dependencies to a minimum and use the same pickup-date calculation for the upcoming list and calendar export so both stay consistent.

### Decisions

- The MVP uses resident-entered schedules and calendar export.
- Supported recurrence patterns, handling of one-time pickup changes, and target calendar applications remain open.

### Next Steps

- [ ] Confirm which recurrence patterns and one-time schedule changes the MVP will support (owner: TBD, due date: TBD).
- [ ] Verify that the pickup list and calendar export show matching dates for weekly and biweekly schedules across a year boundary (owner: TBD, due date: TBD).
- [ ] Select target calendar applications and test reminder import, alert timing, and re-export after a schedule edit (owner: TBD, due date: TBD).
- [ ] Test schedule entry, pickup review, and export on a small screen, with a keyboard, and with a screen reader (owner: TBD, due date: TBD).

[Back to contents](#contents)

---

[Back to Home](Home)
