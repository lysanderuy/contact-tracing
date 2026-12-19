# CpE Contact Tracing brand guidelines

[Docs](README.md) · [Product brief](product-brief.md) · [Product requirements](prd.md)

## Department identity

The project name is **CpE Contact Tracing**. The welcome screen calls the location **DCpE Office**. The [shared header](../app/includes/header.php) pairs the [department logo](../public/assets/dcpe_logo.png) with **Department of Computer Engineering** and **University of San Carlos · Cebu City**. The date and clock sit on the right.

## Visitor and admin screens

Visitor screens center one task in a white card. The welcome screen leads with **USC ID Number** and gives **I’m a guest or visitor** a separate button. Verification pairs the visitor’s name and initials with their details, current status and next action.

The admin dashboard uses the same header over a wider layout. The **Currently Inside** count and visitor cards come first. Search and filters sit with the **Visitor Records** table they control. The **In** and **Out** badges pair text with color.

## Type and color

| Element | Treatment |
| --- | --- |
| Headings, controls and body copy | Sora with a sans-serif fallback |
| Header date and clock | DM Mono with a monospace fallback |
| Primary actions and highlighted words | Blue `#1A5FD4` |
| Main text | Navy `#0F1E35` |
| Background and cards | Page `#F4F7FB`, white cards and `#EEF2F8` input surfaces |

[Visitor styles](../public/css/home.css) and [admin styles](../public/css/admin.css) define these values separately.

## Action labels

**Confirm & Sign In** and **Confirm & Sign Out** tell visitors which action will follow verification. **Mark Signed Out** records a visitor’s departure from the admin side. **Logout** ends the administrator’s own session.
