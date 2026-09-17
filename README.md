# Lantern — Releases

Downloadable builds of **Lantern**, a tool for connecting to PowerSchool and running SQL based reports.

This repository hosts release binaries only. Each version is published under [**Releases**](../../releases) with installers for macOS, Windows, and Linux.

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

`docker-stack-<version>.tgz` is a Compose stack that builds this release by tag. It includes the
transport your district needs — an F5/OpenConnect VPN for PowerSchool-hosted districts, an SSH
jump host, or a Tailscale/Headscale subnet router — selected by profile, and a health endpoint
that reports each path separately. `docker/README.md` inside the archive covers the detail.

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

## What is Lantern?

Lantern gives educators (Principals, Counselors, Teachers, etc) an easy to use interface for running SQL reports against PowerSchool.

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

### Back end features

- Multiple connection methods
  - Direct on the district network, Cloudflare Tunnel, device VPN, SSH jump host, or a
    Tailscale/Headscale subnet router
- User Account Management
  - One session per user; an admin can cut off access immediately by disabling the account
- Location Management
- The ability to Hairpin data to Powerschool via AutoComm
- The ability to Hairpin data (users, locations) to Lantern
- SFTP Connection Management
  - Store multiple SFTP connections in order to meet your district's needs
- Database Connection Management
  - Connect directly or use Bitwarden Secrets Manager to mask your connection information
- Exportable Audit Log
- Ability for admin to run SQL against Lantern's internal database
- Pre-configured templates for building t-list SQL reports
- SSO via Google or Microsoft OIDC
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

Lantern does not collect or store any student information. Lantern does not collect or store any user information. Your district, your data.

Reports run fresh every time. Results are displayed or delivered and then discarded — nothing is
cached or stored between runs.

**A valid license is required to run reports against live data.**

## Support

Questions or access requests: lantern.deskbound891@passmail.net
