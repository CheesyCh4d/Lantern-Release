# Lantern — Releases

Downloadable builds of **Lantern**, a tool for connecting to PowerSchool and running SQL based reports.

This repository hosts release binaries only. Each version is published under [**Releases**](../../releases) with installers for macOS, Windows, and Linux.

## What is Lantern?

Lantern gives educators (Administrators, Principals, Counselors, Teachers, etc) an easy to use interface for running SQL reports against PowerSchool.
Lantern does not collect or share your data, and it never will.

### Front end features

- Report Categorization & Favoriting
- Scheduled Report runs and delivery via SFTP/email
  - Every run records where it went — recipients, or server and file name — alongside the row
    count and duration
- The ability to Follow report creators
- Build, Save, and Export Pivot Tables based on report results
- Build, Save, and Export Charts based on pivot table results
- Share report results via direct link
- Curated list of ready to run reports for every district
- Interface scale, accent colour and editor layout follow your account across machines
- Password reset by email, when a mail server is configured

### Publishing to PowerSchool

- Turn any saved report into a page inside PowerSchool itself, under **Data and Reporting →
  Lantern Reports**
- Lantern builds the installable plugin: the menu page, a page per report, and `plugin.xml`
- Per-report page layout — title, column headings, order, alignment, header colour, and
  whether a page returns district-wide rows, one school's, or both
- Test a page against a chosen school before publishing it
- Staff run the reports in PowerSchool with their own PowerSchool permissions; nothing is
  pasted or configured on their side

### Back end features

- Multiple connection methods
  - Lantern reaches PowerSchool directly on the district network, over a device VPN, through
    an SSH jump host, or via a Tailscale/Headscale subnet router
  - Staff reach Lantern on the district network, or from anywhere through a Cloudflare Tunnel
- User Account Management
  - One session per user; an admin can cut off access immediately by disabling the account
- Location Management
- The ability to Hairpin data to Powerschool via AutoComm
- The ability to Hairpin data to Lantern
- SFTP Connection Management
  - Store multiple SFTP connections in order to meet your district's needs
- Database Connection Management
  - Connect directly or use Bitwarden Secrets Manager to mask your connection information
- Backup and restore
  - Lantern backs itself up before every update and keeps the recent ones; restore from the
    list or from a file you downloaded
- Exportable Audit Log
- Read-only views over Lantern's own metadata, queryable by an admin from the editor
- Pre-configured templates for building t-list SQL reports
- In-app Setup Guide, and a setup checklist built from your deployment answers

### Database Administrator features

- Full IDE for writing code directly in Lantern
- Ability to browse, search, and favorite all database tables
- Full Data Dictionary integration for PowerSchool
- Save code written often as "Snippets"
- Joins written often can be saved and reused
  - Lantern will suggest saving Joins if they're not in your catalogue
- "PII" flag and configuration per report
- Export query results in multiple formats, or move directly to the Pivot Table & Chart Builder
- Supports connecting to Github for report syncing to Lantern


## Download

Grab the latest build from the [Releases page](../../releases/latest):

| Platform | File |
|----------|------|
| macOS | `Lantern-<version>-<arch>.dmg` |
| Windows | `Lantern-<version>-x86_64-setup.exe` |
| Linux | `Lantern-<version>-x86_64.AppImage` |
| Docker | `docker-stack-<version>.tgz` |

The installers are not yet signed, so the first launch warns you once per machine: on macOS,
right-click the app and choose **Open**; on Windows, **More info → Run anyway**.

### Running it on a server

Scheduled delivery and AutoComm write-back need Lantern running when nobody is signed in. The
Linux AppImage installs itself as a service:

```sh
chmod +x Lantern-<version>-x86_64.AppImage
./Lantern-<version>-x86_64.AppImage --install-service
```

### Running it in Docker

`docker-stack-<version>.tgz` is a Compose stack that builds this release by tag.

It carries a client for each way of reaching PowerSchool, started by profile: an
F5/OpenConnect VPN for PowerSchool-hosted districts, an SSH jump host, or a
Tailscale/Headscale subnet router. A host already on the district network needs none of them.
You supply the credentials — a VPN account, a jump host, an auth key — in `.env`; the stack
runs the client, it does not get you the access.

It also runs a health endpoint that reports each path separately, opening a real connection to
your Oracle listener through the tunnel.

## Setting up

Lantern configures what lives inside Lantern: database connections, accounts, locations, SFTP
destinations, schedules and reports.

It cannot configure the things around it. A VPN account from PowerSchool, a jump host, a
Cloudflare tunnel, an AutoComm import on the PowerSchool side, a firewall rule — those are
requests to other people and systems, and what you need depends on how your district is hosted.

Lantern asks two questions when you start: how your district will use Lantern, and how it
reaches PowerSchool. From your answers it builds a checklist of only the steps that apply.
It will tell you what it needs and what to do next; it
cannot do those parts for you.

## Your data

**Lantern never takes data from your SIS for itself, and never shares anything with a third
party. Ever.**

Reports run fresh every time. Results are displayed or delivered where you send them, then
discarded — nothing is cached, snapshotted, or kept between runs. Lantern is an interface to
your database, not a copy of it. No student record is ever written into Lantern, and no
district data is ever sent to us or to anyone else.

Lantern runs on a machine you control and connects to your PowerSchool database directly. What
it keeps there is its own: staff accounts, the reports and schedules people have built, and an
audit log of who did what and when — which records the action, never the data involved.

Two things reach us, and neither carries district data: a check that the licence is current, and a check for a newer version.

**A valid license is required to run reports against live data.**

## Support

Questions or access requests: lantern.deskbound891@passmail.net
