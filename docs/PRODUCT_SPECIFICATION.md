# ABUJA32 — Product & Functional Specification
**Version:** 0.1 (working draft)  
**Status:** Foundation specification — review required before production implementation  
**Repository:** https://github.com/louiz023/Abuja32  
**Product:** ABUJA32 — The City. The Game.

## 1. Product vision
ABUJA32 is a digital home for an 11-a-side, 32-team, single-elimination football tournament for communities across the Federal Capital Territory (FCT), Nigeria. It should feel like a live football competition: energetic, easy to navigate on mobile, visually rich, and trustworthy about what is confirmed versus what is still pending.

The public website and the private competition-management dashboard are separate experiences sharing one trusted data source.

## 2. Confirmed direction
- Geographic scope: the entire FCT, organized under its six Area Councils: Abuja Municipal Area Council (AMAC), Bwari, Gwagwalada, Kuje, Kwali and Abaji.
- Competition size: 32 teams.
- Match format: 11-a-side.
- Tournament format: single-leg knockout.
- Competition structure: Round of 32, Round of 16, Quarter-finals, Semi-finals and Final.
- Visual direction: hybrid football-first design, using the premium dark visual character and motion cues discussed from Workfolio as inspiration, not copying a portfolio layout.
- Public palette direction: deep navy, vivid stadium green, white and muted neutral text.
- Administration: a separate, private admin dashboard inspired by operational dashboard patterns such as AppDashboard.
- The existing HTML preview is not a production registration system. It explicitly tells visitors that submissions are not connected to a database.

## 3. Geographic model and team allocation
The FCT's six Area Councils are the top-level geographic structure. The competition will contain exactly 32 team places across the FCT.

**Important:** the final list of 32 team zones and the allocation of places per Area Council are not yet approved. Do not invent or publish a definitive allocation. Prepare a proposed zone map using recognizable districts, satellite towns and communities; check for duplicated or ambiguous boundaries; then submit the list for organizer approval before enabling area-based registration.

Each approved team zone should have:
- a unique stable identifier;
- a public display name;
- its parent Area Council;
- a concise boundary/eligibility description;
- an active/inactive status;
- one team slot unless the approved competition rules explicitly state otherwise.

A team must be assigned to one approved zone only. The admin must be able to correct an assignment with an audit record. The system must prevent duplicate active teams from occupying the same exclusive zone.

## 4. Public website
### 4.1 Primary navigation
- Home
- Tournament
- Teams
- Fixtures & Results
- Bracket
- News/Updates (can remain hidden until content exists)
- Register

Navigation must work well on small screens and make the next useful action obvious.

### 4.2 Home page
The home page should prioritize:
- tournament identity and a strong football-led hero;
- registration status and a clear call to action;
- verified tournament facts only;
- next confirmed fixture or a clear “fixtures not released yet” state;
- latest verified results;
- a visual route through the knockout rounds;
- featured teams only after they are approved;
- organizer contact and essential competition information.

Never display invented countdowns, match dates, scores, team badges, player names or attendance figures as if they are real.

### 4.3 Tournament information
Explain the 32-team single-elimination format, 11-a-side rules, eligibility, registration process, match rules and organizer contact. Any rules not yet supplied by the organizer must be marked “to be confirmed” in the admin and omitted from definitive public claims.

### 4.4 Teams directory
Visitors can browse the approved teams, filter by Area Council/zone, and open a team profile. A team profile may show its approved name, zone, crest, squad (only where consent and publication approval exist), and verified tournament record.

### 4.5 Fixtures, results and bracket
- Display only fixtures created and published by authorized competition staff.
- Each fixture has a round, participating teams, scheduled date/time and venue when confirmed, status, and result when verified.
- The bracket must advance winners automatically only after an authorized result is finalized.
- Support scheduled, postponed, live (only if live match operations are actually supported), completed and cancelled states.
- A result correction must be permission-controlled and audit logged.
- Do not fabricate a live score or imply real-time coverage where none exists.

## 5. Registration and eligibility
### 5.1 Team registration
The registration flow should collect only the information required to review a team application, such as:
- proposed team name;
- requested/claimed zone;
- captain or authorized representative name;
- contact phone and email;
- team representative's agreement to competition rules;
- optional crest/logo upload.

A submission is an application, not automatic acceptance. Show a clear confirmation/reference after successful submission and explain that the organizer must review it.

### 5.2 Squad registration
The competition is 11-a-side. The final squad size, substitute limit, age rules, identity checks, transfer rules and registration deadlines are organizer decisions and must be configured before player registration opens. Do not invent these rules.

Collect only necessary player information. Any identity documents or sensitive records must be restricted to authorized staff, protected from public access, and retained only as long as operationally necessary.

### 5.3 Application states
At minimum: draft, submitted, under review, approved, rejected, and withdrawn. Applicants should receive a clear status message through the contact channel selected by the organizer. Do not expose private applicant details publicly.

## 6. Private admin dashboard
The admin dashboard must be on a separate protected route and must not expose administrative data or actions to public visitors.

### 6.1 Initial roles
- Super Admin: full configuration and access control.
- Competition Manager: tournament setup, teams, fixtures, results and publication.
- Registration Officer: review team/player applications and update registration status.
- Match Official/Result Officer: enter match events/results within assigned permissions.

The exact role assignments and named accounts will be configured by the organizer. Enforce permissions on the server/data layer, not merely by hiding buttons in the interface.

### 6.2 Admin modules
- Overview: application counts, approved teams, pending reviews, upcoming fixtures and recent activity.
- Area/zone management: maintain the approved 32-zone map and team-slot status.
- Team management: review, approve, edit, suspend and archive teams.
- Player/squad management: review eligibility and squad submissions.
- Tournament setup: configure rounds, draw and tournament status.
- Fixture management: create, schedule, reschedule and publish fixtures.
- Match centre: enter and verify results; advance winners.
- Content management: publish official notices and updates.
- User and role management.
- Audit log: record who changed important data, what changed and when.

### 6.3 Security requirements
- Secure sign-in and server-side authorization.
- No public admin registration.
- Least-privilege roles.
- Validate all inputs on the server.
- Protect private applicant/player information.
- Rate-limit public forms and authentication endpoints.
- Keep secrets out of source control and browser code.
- Record sensitive admin actions in an audit log.
- Provide a safe recovery process for the primary administrator.

## 7. Core data entities
The implementation should model at least:
- AreaCouncil
- TeamZone
- Team
- TeamApplication
- Player
- SquadRegistration
- Tournament
- TournamentRound
- Fixture
- MatchResult
- Announcement
- AdminUser / Role
- AuditEvent

Use stable IDs and explicit statuses. Avoid storing the same team or fixture facts in multiple unrelated places. The database must enforce important uniqueness and relationship rules.

## 8. Tournament logic
For a standard 32-team single-elimination bracket:
- Round of 32: 16 fixtures;
- Round of 16: 8 fixtures;
- Quarter-finals: 4 fixtures;
- Semi-finals: 2 fixtures;
- Final: 1 fixture;
- Total: 31 fixtures.

No third-place playoff is included unless the organizer later approves it. The initial draw method, seeding policy, home/away designation (if any), tie-break procedure, extra-time/penalty rules, walkovers and protest process remain to be confirmed.

The bracket must reject impossible progression, such as a team appearing twice in the same round or a later-round fixture receiving a winner before the prior fixture is finalized.

## 9. Visual and interaction direction
### Public experience
- Football-first, editorial sports presentation rather than a portfolio structure.
- Strong typography, energetic match imagery and clear hierarchy.
- Deep navy foundation with stadium-green accent and high-contrast text.
- Match cards, team identity, round indicators and bracket visualization should be recognizable at a glance.
- Subtle motion only where it improves feedback; avoid heavy animation that slows mobile devices.
- Responsive layouts designed mobile-first.

### Admin experience
- Separate dashboard shell with sidebar/navigation, compact data tables, filters, status labels, review queues and clear action confirmations.
- Prioritize speed and clarity over decorative effects.
- Support mobile review for essential tasks, while keeping complex management usable on desktop.

## 10. Accessibility, performance and reliability
- Semantic HTML and keyboard-operable controls.
- Accessible labels, visible focus states and adequate contrast.
- Responsive images and optimized assets.
- Good mobile performance on typical Nigerian mobile networks.
- Useful loading, empty, success and error states.
- Form validation that explains how to correct mistakes.
- Backups and a documented restore procedure before launch.

## 11. Technical architecture — decision pending
The current repository contains a single README with an embedded static HTML preview; it does not yet contain a production application structure or connected registration backend.

Choose the frontend framework, database/auth provider, image storage, hosting and deployment pipeline after checking the existing connected accounts and project constraints. Do not assume a backend, hosting provider or API key is already configured for ABUJA32. Keep environment secrets in the hosting provider's secret store, never in committed files.

## 12. Delivery phases and acceptance gates
1. **Foundation:** approve this specification, geographic zone map, eligibility and competition rules.
2. **UX/design:** create public-site and admin wireframes; test the mobile navigation and key user journeys.
3. **Application foundation:** establish source structure, database schema, authentication and role enforcement.
4. **Registration:** implement and test team/player applications, review workflow and privacy boundaries.
5. **Tournament operations:** implement team directory, draw, fixtures, results, bracket progression and audit trail.
6. **Content and polish:** announcements, imagery, accessibility, responsive behavior and empty/error states.
7. **QA and launch:** test permissions, form abuse, duplicate zones, bracket edge cases, mobile devices, backups and deployment.

Production launch is blocked until the organizer approves the 32-zone map, competition rules, privacy notice, administrator access and hosting configuration.

## 13. Verified starting point
Repository inspection on 7 December 2026 confirmed:
- Repository: `louiz023/Abuja32`
- Default branch: `main`
- Current tree contains only `README.md`
- Current README contains a single-page HTML preview embedded in Markdown.
- The team form is explicitly marked as a preview and is not connected to a registration database.
- No production app source tree or backend configuration was present in the inspected repository tree.

## 14. Source notes
- FCT Administration FAQ identifies the six Area Councils: https://www.fcta.gov.ng/faq/
- The current Constitution's FCT schedule also lists the six Area Councils and their headquarters: https://www.fcthighcourt.gov.ng/wp-content/uploads/2022/01/Nigeria_Constitution_1999_en.pdf
- Template inspiration references: Workfolio and AppDashboard at BootstrapMade. These are visual references only; template reuse must comply with the applicable BootstrapMade licence.

---
**Review status:** Working draft. Items explicitly marked “to be confirmed” are intentionally not assumed.
