# CpE Contact Tracing

[Documentation](docs/README.md) · [Architecture](docs/architecture.md) · [Development](docs/development.md)

- Page and API routes use separate allowlists in `public/index.php`. Admin pages use the page guard and admin APIs call `require_admin()`.
- Registration creates the profile and first visit in one transaction. Visitor and admin sign-outs share `app/api/visitors/sign.php`.
- Check changed PHP files with `php -l` and JavaScript files with `node --check`. Use the relevant visitor and admin checks in the development guide with fictional records.
