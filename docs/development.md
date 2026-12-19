# CpE Contact Tracing development

[Docs](README.md) · [Architecture](architecture.md) · [Product requirements](prd.md)

## Local setup

Use PHP with MySQLi and a local MySQL-compatible database. XAMPP includes PHP, Apache and the database service. The application serves its CSS and JavaScript directly from `public/`.

1. Start the local database service. In XAMPP, start **MySQL**.
2. Import [database/schema.sql](../database/schema.sql) into a fresh local instance. The script creates and selects `contact_tracing` and creates the three tables.
3. Check that `config/db.php` points to the local database. This file is tracked, so keep local credential changes out of commits.
4. From the repository root, run `php -S 127.0.0.1:8000 -t public`. Open [visitor entry](http://127.0.0.1:8000/) or [admin login](http://127.0.0.1:8000/?page=admin_login).

With XAMPP’s Apache and the checkout at `htdocs/contact-tracing/`, start **Apache** and open [the public directory](http://localhost/contact-tracing/public/) instead. The **Admin access** link opens the login page.

The [legacy column migration](../database/migrations/001_remove_unused_visitor_columns.sql) drops `middle_name` and `email` from older visitor tables. Skip it for fresh installations. Back up existing data before applying it to a database that still has both columns.

## Create a local admin account

The schema leaves `admins` empty. Run the following command in a private terminal, type a local test password and press Enter. The terminal displays what you type.

```sh
php -r "echo password_hash(rtrim(fgets(STDIN)), PASSWORD_DEFAULT), PHP_EOL;"
```

Replace the two placeholders below with a local username and the generated hash. Run the statement in the local `contact_tracing` database.

```sql
INSERT INTO admins (username, password)
VALUES ('<local-username>', '<generated-hash>');
```

## Check the main flows

Use fictional profiles and separate browser windows for visitor and admin work.

1. Register an unused USC ID. Confirm the first sign-in succeeds and the screen returns home after five seconds.
2. Look up the same ID. Confirm the page offers **Confirm & Sign Out**. Sign out, then look up the ID again and sign back in.
3. Choose guest entry and register a different visitor with a unique test contact number. Check that the same number retrieves that profile.
4. Sign in as an administrator. Check both open visits, search for the USC ID and verify that the profile has one closed visit and one open visit.
5. Choose **Mark Signed Out** for the guest. Check that the guest leaves **Currently Inside** and the completed visit remains in **Visitor Records**.
6. Choose **Logout** and reopen `?page=admin_dashboard`. Expect the login page.

For changes to PHP or JavaScript, check each affected file with `php -l <file.php>` or `node --check <file.js>`. The repository has no configured test runner, type check or project-wide lint command.
