# Property Lead Desk

A lightweight, open-source property lead tracker for small real-estate teams. It runs in a browser without a server or build tools.

## Features

- Add, edit, search, filter and delete property leads
- Track locality, property type, budget, lead source, status and next follow-up
- Dashboard counts for active leads, scheduled visits and closed deals
- Import and export CSV backups
- Responsive layout for desktop and mobile
- Local-first storage using the browser's `localStorage`

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Add a lead.

No installation, account, API key or paid service is required.

## Data and privacy

This is an early, single-user prototype. Data stays in the browser profile on the device where it was entered. There is no authentication, encryption, cloud backup, access control, audit log or team synchronization. Clearing browser data can erase saved leads. Export CSV backups regularly.

Do not use this prototype for sensitive personal data or as the sole system of record for a business. Before using real customer information, assess applicable privacy and data-protection obligations and add appropriate security controls.

## CSV format

The importer accepts CSV files with these headers:

`name,phone,locality,propertyType,budget,status,followUp,source,notes`

The easiest way to create a compatible file is to use **Export CSV**.

## Roadmap

- [ ] Follow-up reminders
- [ ] Lead assignment and team roles
- [ ] Activity history
- [ ] Automated tests
- [ ] Optional secure backend and authentication
- [ ] Accessibility review

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and feature requests are welcome through GitHub Issues.

## License

MIT. See [LICENSE](LICENSE).
