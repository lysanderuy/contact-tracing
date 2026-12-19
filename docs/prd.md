# CpE Contact Tracing product requirements

[Docs](README.md) · [Product brief](product-brief.md) · [Architecture](architecture.md)

## Visitor lookup

| Entry point | Input | If the lookup finds no profile |
| --- | --- | --- |
| USC ID Number | A nonempty USC ID after trimming spaces | Registration keeps the ID read-only. |
| I’m a guest or visitor | A contact number with 10 or 11 digits | Registration keeps the contact number read-only. |

Contact numbers use digits only. The guest lookup checks all profiles, so it can also find a USC visitor by phone. The verification screen lets the visitor check the match and go back if the details belong to someone else.

## Recording a visit

| Situation | Visitor action | Result |
| --- | --- | --- |
| First visit | Enter first name, last name and contact number. Barangay, city and province are optional. | Registration creates a profile and signs the visitor in. |
| Returning after a completed visit | Check the saved details and choose **Confirm & Sign In**. | A new visit starts. The previous visit stays in the history. |
| Leaving with an open visit | Check the saved details and choose **Confirm & Sign Out**. | The most recent open visit receives a departure time. |

After a successful action, the confirmation screen shows the action and the visitor’s name. It includes the timestamp when the sign endpoint returns one. The screen returns home after five seconds.

## Admin dashboard

Administrators sign in through **Admin access**. **Currently Inside** shows open visits with each visitor’s name, ID or contact number and arrival time. Reloading the dashboard picks up changes made on another screen.

**Visitor Records** lists visits newest first, ten per page. A visitor can appear more than once.

- Search by first or last name, USC ID, contact number, barangay or city.
- Select a visit status or a period. **Today**, **This Week** and **This Month** use the sign-in date.
- Narrow the results to **USC** or **Guest**. The distinction depends on whether the profile has a USC ID.

Open a name or a current visitor card to see the profile, first visit and visit history. For an open visit, **Mark Signed Out** asks for confirmation and records the current time. **Logout** ends the administrator’s session and leaves visitor records unchanged.
