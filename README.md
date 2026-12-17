### 🐳 Ingwe Bika LIMS 4 - Docker Suite

This repository provides an official Docker-based distribution of [Bika Open Source LIMS](https://www.bikalims.org).

Ingwe is a powerful, feature‑rich laboratory information management system built on the rock‑solid foundation of Senaite. At its core, Ingwe shares Senaite's modern architecture, clean UI, robust API, and proven modularity. It's used by labs around the world for sample tracking, analytical workflows, instrument integration, QC, results reporting, invoicing and supporting ISO 17025 accreditation.

But Ingwe goes further. Professionally supported by [Bika Lab Systems](https://bikalabs.com), Bika and Senaite service provider since 2002, Ingwe delivers more than a platform - it delivers two decades of deep domain expertise, innovation, and commitment to your lab's success.

With Ingwe, you get all of Senaite's core strengths, plus extensive enhancements and refinements commissioned by forward‑thinking laboratories and maintained by the Bika team. The result is a more capable and more efficient LIMS - backed by dedicated support from the people who have been perfecting laboratory solutions for over 20 years.

💡 The release contains only Docker packaging, deployment scripts, and documentation - not the application source code which lives in their own repositories.
It aims to install a fully functional LIMS with key-add-ons, ready to be used. Not all available add-ons have been integrated and are available from their source repositories. See the Manifest below.

**NB Full installations** are better suited for development environments, and including a load balancer, for production environments.  Please see the [Installation Manual](https://github.com/bikalims/bika.documentation/blob/main/docs/BikaSenaiteServerIntroduction.md).

## Content

- [Preinstalled and Activated](#preinstalled-and-activated)
- [Backup and Disaster Recovery](#backup-and-disaster-recovery)
- [Quick Start](#quick-start)
- [Ingwe 4.2.1](#ingwe-421)
- [Client form troubleshooting](#client-form-troubleshooting)
- [Change the admin password](#change-the-admin-password)
- [Configuration](#configuration)
- [Upgrading](#upgrading)
- [Uninstall](#uninstall)
- [Component Versions](#component-versions)
- [Licence](#licence)
- [Resources](#resources)
- [Support](#support)
- [Disclaimer](#disclaimer)
### Preinstalled and Activated

#### Senaite Core
- senaite.core - The main framework providing the foundation for Senaite/Bika LIMS
- senaite.app.listing - ReactJS listing component for modern, dynamic listings
- senaite.lims - Meta package installing all required dependencies for Senaite/Bika LIMS
- senaite.impress - Rendering of Certificates of Analysis (COAs) to PDF
- senaite.storage - Sample Storage module

#### Bika-managed Add‑ons
- senaite.instruments - Collection of instrument interfaces, updated regularly
- senaite.sampleimporter - Bulk Sample Imports from spreadsheets
- senaite.samplepointlocations - Two‑tier Sample Point structure, per Location
- senaite.timeseries - Enables tabled and graphed Time Series results
- senaite.crms - Improved reference sample management
- bika.ui - Makes branding the LIMS easier and restores Bika iconography to replace default black and white scheme
- bika.coa - Collection of COA templates
- bika.extras - Collection of smaller refinements not substantial enough for their own releases
- bika.reports - First drive to reserect Bika Managment Reports. Some interesting new ones, the rest being refactored

##### Since 4.1
- senaite.receivedemail - Posts a ‘Sample received’ email to client on sample receipt
- senaite.timeseries - Measuring and graphing results that evolve over time

##### Since 4.2
- senaite.batch.invoices - Issues invoices per Batch

### Backup and Disaster Recovery

For production installations, refer to the
[Production Backup and Restore Procedure](docs/production-backup-and-restore.md).

This guide covers local and remote backups, managed infrastructure,
disaster recovery, backup maintenance and restoration procedures.

### Quick Start

On Windows, install _Git for Windows_ and _Docker Desktop_. In Linux, _Git_ and _Docker_. Start Docker.

In a Terminal window:

#### 1. Clone the repository
```bash
git clone https://github.com/bikalims/bika.lims.git
cd bika.lims/4.2.1
```
#### 2. Start the stack
```bash
docker compose up -d
```
Your Bika LIMS instance will be available at: http://localhost:8081/bikalims/ (or the host machine’s IP/domain)
User admin / admin

### Ingwe 4.2.1

This maintenance release fixes the add-on profile dependency that could leave
**Add Client** showing only Bank details and Preferences. `bika.reports` now
depends on the `senaite.core:default` profile, preserving SENAITE's edit-template
precedence after installation. No JavaScript rebuild or change to the Compose
profile order is needed.

All 20 Git sources are pinned to commit hashes in
[`4.2.1/buildout.cfg`](4.2.1/buildout.cfg). See the
[`4.2.1` README](4.2.1/README.md) for local builds and Docker Hub publishing.
The Compose configuration uses the `bikalims/bikalims:v4.2.1` image.

### Client form troubleshooting

If an existing site shows only Bank details and Preferences when adding a Client:

1. Back up the database and blob storage.
2. Navigate to **Admin → Site Setup → Manage Interface → portal_quickinstaller**.
3. Select **senaite.core** and click **Reinstall**.
4. Return to **Clients → Add Client** and check that all four tabs are available.

This repairs the existing site's template configuration without recreating the
site or rebuilding JavaScript. Creating a new site through the normal SENAITE/Bika
site setup also worked in testing, but does not transfer existing data.

### Change the admin password
Please see [Changing the admin password](https://www.bikalims.org/new-manual/some-technical-matters/changing-the-admin-password)

### Configuration
Your new LIMS wil be functional but empty, ready for you to configure. See the [Configuration](https://www.bikalims.org/new-manual/configuration) chapter in the manual, specifically [Order of Configuration](https://www.bikalims.org/new-manual/configuration/order-of-configuration). The 4.2 upgrade include spreadsheets to upload a sandpit configuration, see [Upload a test configuration](https://www.bikalims.org/new-manual/configuration/configure-bika-senaite-using-spreadsheet-imports/upload-a-test-configuration) in the manual

### Upgrading

#### 1. Pull the latest release. Rebuild and Restart:
```bash
docker compose pull && docker compose up -d --build
```
#### 2. Upgrade the add-ons on the Add-ons setup page
Use the Admin Setup screen to navigate to add-ons, /bikalims/prefs_install_products_form, and press the [Upgrade] buttons for the add-ons that require upgrading

**NB** For major upgrades, check the Release Notes for special instructions.

### Uninstall
```bash
docker compose down -v
```
This will also remove the DB

### Component Versions

Client Divisions is included in the upcoming Ingwe 4.3.0 release.

| Component                    | Version | License | Upstream Source |
|------------------------------|---------|---------|-----------------|
| senaite.core                 | 2.7.15 | GPL-2.0 | [GitHub](https://github.com/senaite/senaite.core) |
| senaite.app.listing          | 2.7.0 | GPL-2.0 | [GitHub](https://github.com/senaite/senaite.app.listing) |
| senaite.lims                 | 2.7.0 | GPL-2.0 | [GitHub](https://github.com/senaite/senaite.lims) |
| senaite.impress              | 2.7.0 | GPL-2.0 | [GitHub](https://github.com/senaite/senaite.impress) |
| senaite.storage              | 2.7.0 | GPL-2.0 | [GitHub](https://github.com/senaite/senaite.storage) |
| bika.ui                      | 2.6.0 | GPL-2.0 | [GitHub](https://github.com/bikalims/bika.ui) |
| bika.coa                     | 2.7.0 | GPL-2.0 | [GitHub](https://github.com/bikalabs/bika.coa) |
| senaite.instruments          | 2.0.0 | GPL-2.0 | [GitHub](https://github.com/senaite/senaite.instruments) |
| senaite.sampleimporter       | 1.0.0 | GPL-2.0 | [GitHub](https://github.com/senaite/senaite.sampleimporter) |
| senaite.timeseries           | 1.0.0 | GPL-2.0 | [GitHub](https://github.com/bikalims/senaite.timeseries) |
| senaite.samplepointlocations | 1.0.0 | GPL-2.0 | [GitHub](https://github.com/senaite/senaite.samplepointlocations) |
| bika.extras                  | 1.0.0 | GPL-2.0 | [GitHub](https://github.com/bikalabs/bika.extras) |
| senaite.crms                 | 1.0.0 | GPL-2.0 | [GitHub](https://github.com/bikalims/senaite.crms) |
| bika.reports                 | 2.0.0 | GPL-2.0 | [GitHub](https://github.com/bikalims/bika.reports) |
| senaite.clientdivisions      | 1.0.0 | GPL-2.0 | [GitHub](https://github.com/bikalims/senaite.clientdivisions) |
| senaite.receivedemail        | 1.0.0 | GPL-2.0 | [GitHub](https://github.com/bikalims/senaite.receivedemail) |
| senaite.batchinvoices        | 1.0.0 | GPL-2.0 | [GitHub](https://github.com/bikalims/senaite.batch.invoices) |

### Licence
This repository’s Docker packaging and documentation are licensed under the GPL-2.0 (see LICENSE).
All bundled upstream components retain their original licenses.
License files for each component are included in their own repos.

### Resources
- [Bika LIMS GitHub Source Repository](https://github.com/bikalims)
- [Senaite GitHub Source Repository](https://github.com/senaite)
- [Docker Hub Images](https://hub.docker.com/u/bikalims)
  
### Support
- [Join the Bika Slack room](mailto:info@bikalabs.com?subject=Please%20subscribe%20me%20to%20Bika%20Slack)
- [Report issues, request improvements](https://bika.atlassian.net/jira/dashboards/10000)

###  Disclaimer
This repository does not contain the source code of Bika LIMS itself.
It is a packaging and deployment solution designed to make running Bika LIMS in Docker easy and consistent.
