# CpE Contact Tracing architecture

[Docs](README.md) · [Product requirements](prd.md) · [Development](development.md)

## Request paths

[The PHP entry point](../public/index.php) routes `?page=` requests to templates in `app/pages/` and `?api=` requests to handlers in `app/api/`. It checks each name against an allowlist. The default page is `home`.

Templates use shared header and footer files to load styles and scripts. Scripts in `public/js/` submit forms with Fetch and render JSON responses. [API helpers](../app/includes/api_helpers.php) start the session, set the response format and expose request method and admin checks.

## From lookup to departure

| Request | What happens |
| --- | --- |
| `POST visitors/check` | Find a profile by USC ID or normalized contact number. Read the latest visit to choose the next action. |
| `POST visitors/register` | Insert the profile and its first visit in one transaction. A failed transaction rolls back both writes. |
| `GET visitors/get` | Load a profile for verification or confirmation. |
| `POST visitors/sign` | Insert a visit for `sign_in` or timestamp the latest open visit for `sign_out`. The admin sign-out controls call this same handler. |

The [schema](../database/schema.sql) separates the visitor’s current profile in `visitors` from arrival and departure times in `visit_logs`. Records link to a visitor by ID. They show the profile’s current details even for earlier visits.

A USC ID is unique when present. Contact numbers are indexed and can repeat. A lookup by a shared number returns one match, which is why the verification screen shows the visitor’s details before recording an action.

## Reading visit status

An open visit has a null `sign_out`. The visitor flow checks the most recent visit. The dashboard’s `admin/signed_in` query lists every open visit, and `admin/visitor` treats any open visit as current. The schema allows more than one open visit per person. If a sign-in is recorded twice, a single sign-out can leave an older visit visible on the dashboard.

The dashboard fetches the open visits and paginated `admin/visitors` results separately. Searching or filtering refreshes only the records table. A dashboard sign-out reloads both lists. Changes from another screen appear on the next relevant fetch. The clock in the header runs locally and does not trigger a data refresh.

## Admin access

The login form sends a session token with the submitted credentials. The login handler checks that token, verifies the password against the hash in `admins` and regenerates the session ID. The [page guard](../app/includes/auth_guard.php) redirects unauthenticated visitors to the login page. Admin data handlers check the session separately and return HTTP 401 if it is missing. The visitor lookup and sign-in flows run without an admin session.
