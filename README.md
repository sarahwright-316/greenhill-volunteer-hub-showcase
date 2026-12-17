# Greenhill Volunteer Hub: Portfolio Showcase

> **About this repository.** This is a portfolio summary of a team project. It
> contains **no source code** from the project. The original source code stays
> in a private collaborative repository owned by the course organization. This
> page describes the project and my part in it, based on the project's
> documentation and Git history.
>
> **Live demo:** <https://greenhill-volunteer-hub.vercel.app> (sample data)

---

## Project overview

**Greenhill Volunteer Hub** is a volunteer-management web application built for
the **Greenhill Humane Society**, an animal shelter. It was Project 2 for
**CS 422 Software Methodologies**, built by a four-person team (Group Soar) in
November 2026.

Shelter volunteers often juggle a shift-scheduling tool, email and social media
to find out where they're needed and what's happening. The hub brings that into
one place:

- **Volunteers** find and sign up for open shifts, manage their schedule, read
  and react to community posts ("Happy Tales", events, news, volunteer
  spotlights), and track their hours and badges.
- **Staff** create and manage shifts, publish posts, manage volunteer accounts
  and trained positions, and create and award recognition badges.

The team gathered requirements by interviewing a contact at the shelter, then
worked through a full software process: proposal, a Software Requirements
Specification (SRS), a Software Design Specification (SDS), a Project Plan,
iterative builds and a final working system.

## Technologies used

| Area | Technologies |
| --- | --- |
| Front end | React 19, TypeScript, Vite, React Router, TanStack Query (React Query), CSS Modules, Lucide icons |
| Back end | Python 3.12, Flask, Flask-RESTful, PyMySQL, Argon2 password hashing |
| Database | MySQL 8.0 |
| Testing | Vitest, React Testing Library, jsdom (front end); pytest with an in-process SQLite stand-in for MySQL (back end) |
| Code quality | TypeScript type-checking, oxlint, Prettier |
| Infrastructure | Docker and Docker Compose (MySQL, API and nginx containers), nginx reverse proxy, Vercel for preview builds |
| Design and documentation | Figma mockups, PlantUML (UML diagrams), Typst (SRS, SDS and Project Plan) |
| Collaboration | Git, GitHub issues, pull requests, issue and PR templates, code review |

## Key features

- **Home dashboard:** your next shift, open shifts that need help, recent
  community posts, hours this month, badges earned and past shifts.
- **Shift calendar:** a week view of available shifts with position filters
  and a day strip on phones. Volunteers sign up for a shift or give it back.
- **Community feed:** Happy Tales, events, news and volunteer spotlights, with
  filters, reactions and comments.
- **Recognition and gamification:** hours tracking, earned badges, progress
  toward the next badge, and shift history.
- **Staff administration:** manage shifts, posts, positions, badges and
  volunteer accounts.
- **Accounts:** sign in, profile photos, display name and password changes.
- **Instant feedback:** every action updates the screen immediately
  (optimistic updates) and rolls back with an error message if the server
  refuses it.
- **Responsive design:** layouts for phone, tablet and desktop.

## Software architecture

The system is a classic three-tier web application, run as containers with
Docker Compose:

```text
 ┌──────────────────────┐      ┌──────────────────────┐      ┌────────────┐
 │  GreenhillView       │ /api │  GreenhillAPI        │      │  MySQL 8   │
 │  React + TypeScript  │─────▶│  Flask-RESTful       │─────▶│  database  │
 │  served by nginx     │      │  (Python)            │      │            │
 └──────────────────────┘      └──────────────────────┘      └────────────┘
```

**Front end (GreenhillView)** uses strict layers. Each layer may depend only on
the layers below it:

- **Design system (`ui/`):** reusable components and hooks that know nothing
  about the shelter domain.
- **API boundary (`api/`):** a typed `GreenhillApi` interface with two
  implementations. One calls the real HTTP API; the other is an in-memory mock
  with sample data, used for tests and for a hosted demo that needs no back
  end. A separate wire-format layer converts the server's data shapes to and
  from the app's own domain types.
- **Data layer (`data/`):** React Query hooks for every read, every optimistic
  write and every derived view (schedule, open shifts, hours, badge progress).
- **Feature modules (`features/`):** Home, Shifts, Community, People and Admin
  screens built from the layers above.

**Back end (GreenhillAPI)** is organised into modules that match the SDS:
account management, content management (posts and recognition), shift
scheduling, and a data store that wraps MySQL. REST resources sit on top of
these modules and validate input.

## My contributions

I was a **Software Engineer** on the team. The Project Plan assigned me the
News, Happy Tales and recognition features, the administrator content screens,
and the SDS software-modules section. Everything listed below comes from
commits I authored in the project's Git history.

### Front end

- **Shift calendar.** Built the first version of the Shifts page's week
  calendar component, with its styles and unit tests. The calendar remains in
  the final product.
- **Volunteer engagement and gamification.** Added shift history, a "your
  hours" summary, earned-badge lists, a "next badge" progress card and a
  reusable badge-medal component. This included the data-layer logic that
  works out badge progress, sample data, and unit and screen tests.
- **Community page redesign.** Reorganised the Community page's layout and
  feed grouping, with updated tests. Turned the team's 2026-11-20 prototype
  review notes into Community and navigation changes for review.
- **Visual distinction between shifts and events.** Designed a colour "tone"
  system and subtle kind labels so volunteers can tell shifts from events
  across the calendar, schedule rows and posts, using shared design tokens.
- **Visual polish.** Made reaction buttons more vivid with a reusable icon
  treatment, set the next shift apart on Home, and softened the Community
  page's background cards.

### Integration

- **Front end to API connection.** Authored a large integration commit
  (about 58 files) that connected the React front end to the Flask API. It
  included the HTTP client and wire-format mapping, the login and session flow,
  the nginx and Vite proxy setup, back-end data-store and resource updates,
  realistic sample data (schedules, roles, pictures and badges) and new
  integration tests on both sides.

### Design documentation

- **SDS software modules.** Wrote the SDS section on software modules and the
  UML static and sequence diagrams for the view, shift-scheduling and database
  modules (PlantUML). Later revised those diagrams and the related text so the
  design matched the system as built.
- **Process documents.** Proposed the division of SRS, SDS and Project Plan
  roles, and folded the three-page proposal into the SRS and SDS templates.

## Technical challenges and solutions

- **Showing two kinds of calendar item at a glance.** Shifts and events
  appeared side by side and looked alike. *Solution:* a small set of semantic
  colour tones stored as design tokens, plus a subtle kind label. Every screen
  then uses the same visual language, and changing it later means editing one
  place.
- **Joining a front end built on mock data to a real back end.** The UI was
  first built against an in-memory API, and the server's data shapes differed
  from the app's domain model. *Solution:* keep a single typed API interface
  and add a wire-format translation layer between the two. Screens didn't need
  to change, and both the mock and the real implementation stay testable.
- **Turning hours into motivating recognition.** *Solution:* derive hours,
  badge progress and history in the data layer as pure functions with their
  own unit tests, and keep the components purely presentational.
- **Keeping design documents true to the code.** The design changed during
  implementation. *Solution:* a dedicated pass to correct the UML diagrams and
  module descriptions so the SDS describes the delivered system.

## Software engineering practices

- **A documented process:** user interview, SRS, SDS with UML, a Project Plan
  with roles and a meeting record, and iterative delivery.
- **GitHub workflow:** feature branches, issues, pull requests, issue and PR
  templates, and peer review in pairs.
- **Automated quality checks:** type-checking, linting, formatting, and unit,
  component and integration tests on the front end and the back end.
- **Layered architecture:** a design system independent of the domain, a typed
  API boundary, and a data layer that keeps business logic out of components.
- **Reproducible environments:** the whole stack starts with one
  `docker compose up` command.
- **AI-assisted development:** the team used an AI coding assistant as part
  of its workflow, under review by team members.

## Screenshots and demonstrations

> _Screenshots and a short demo are coming. Placeholders below._

| Screen | Image |
| --- | --- |
| Home dashboard | `![Home dashboard](screenshots/home.png)` |
| Shift calendar (week view) | `![Shift calendar](screenshots/shifts-calendar.png)` |
| Community feed | `![Community feed](screenshots/community.png)` |
| Badges and hours | `![Badges and hours](screenshots/badges.png)` |
| Staff admin | `![Staff admin](screenshots/admin.png)` |
| Phone layout | `![Phone layout](screenshots/mobile.png)` |

- **Demo video:** _link to be added_
- **Live demo:** <https://greenhill-volunteer-hub.vercel.app>. It runs on
  built-in sample data with no back end, so changes reset when you reload.

## Source code availability

The original source code, documentation and history of Greenhill Volunteer Hub
remain in a **private collaborative repository** owned by the course
organization and shared with my teammates. This showcase repository is
independent of it. It contains only this summary and, later, my own screenshots.
I can walk through the code on request where course and team policies allow.

---

_CS 422 Software Methodologies · Group Soar · 2026_
