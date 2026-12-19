# CpE Contact Tracing

CpE Contact Tracing is the visitor log for the Department of Computer Engineering at the University of San Carlos, Talamban Campus in Cebu City. Visitors record their arrival and departure so office staff can see who is signed in and look up past visits.

<p align="center">
  <img src="docs/screenshots/visitor-entry.png" alt="DCpE Office welcome screen with a USC ID field and a separate guest entry option"><br>
  <em>Visitor entry</em>
</p>

<p align="center">
  <img src="docs/screenshots/visitor-verification.png" alt="Returning visitor checking their contact details and signed-in status before confirming sign-out"><br>
  <em>Visitor verification</em>
</p>

<p align="center">
  <img src="docs/screenshots/admin-dashboard.png" alt="Admin dashboard showing four open visits above a searchable table of arrivals and departures"><br>
  <em>Admin dashboard</em>
</p>

The screenshots use fictional visitor records.

## Product overview

| Feature | How it works |
| --- | --- |
| Visitor lookup | Students, faculty and staff enter a USC ID. Guests can use a contact number instead. |
| First visit | A new visitor registers once. The office log records the first sign-in immediately. |
| Return visits | Visitors check their saved details and confirm the next action based on their current status. |
| Currently Inside | Administrators see open visits and can mark a visitor signed out if they forgot to do so. |
| Visitor Records | Search by name, ID, contact number or location. Filter by date, visit status or visitor type and open a profile for its full history. |

## Tech stack

| Area | Technology |
| --- | --- |
| Interface | PHP templates, HTML, CSS and JavaScript |
| Requests | Fetch API and PHP handlers returning JSON |
| Data | MySQL and MySQLi prepared statements |
| Admin access | PHP sessions and password hashes |

## Project structure

```text
app/
├── api/          Visitor, admin and authentication endpoints
├── includes/     Shared layout, session checks and API helpers
└── pages/        Visitor forms, admin dashboard and visitor details
public/
├── index.php     Entry point for pages and API requests
├── assets/       Department logo
├── css/          Visitor and admin styles
└── js/           Page interactions, shared utilities and dialogs
config/           Database connection
database/         Schema and migration scripts
docs/             Product, design and engineering guides
```

## Sign-in and sign-out

Each visitor has one profile that can appear in many visit records. Registration saves the profile and opens the first visit in a single transaction. A returning visitor signs in by opening another visit. Signing out adds a departure time to the latest open visit.

The dashboard lists visits without a departure time under **Currently Inside**. **Visitor Records** also includes completed visits. The [architecture guide](docs/architecture.md) explains how these views update and where they can differ.

## Documentation

Start with the [documentation index](docs/README.md). The [product brief](docs/product-brief.md) covers the department’s needs, the [requirements](docs/prd.md) describe the visitor and admin workflows, and the [development guide](docs/development.md) covers local setup and admin account creation.
