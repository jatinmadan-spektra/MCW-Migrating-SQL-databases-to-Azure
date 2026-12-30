# Changelog: Ignite 2026 refresh (draft)

Status: draft on branch `ignite2026-refresh`. Lab 1 (Exercises 1 to 4) is live tested on the current environment template. A launch with the corrected template is still to be tested. Lab 2 is a draft and is not live tested.

## Files changed

| File (`Hands-on lab/`) | Change |
|---|---|
| `Getting-started-V2.md` | List typo fixed. |
| `..._01.md` | Overview rewritten for SSMS 22, DMS in the portal, regional VNet integration and Defender naming. The SQL Server 2008 R2 story is kept, with a SQL Server 2022 staging server as the source. |
| `..._05.md` | Rewritten. Assessment moves from Azure Data Studio to SSMS 22. |
| `..._06.md` | Rewritten. Online migration and cutover move to the Azure portal. Method comparison, service tier notes and ephemeral Cloud Shell added. |
| `..._07.md` | Broken step references and numbering fixed, database name filled in automatically. |
| `..._08.md` | Regional VNet integration with a dedicated subnet. VPN gateway text removed. |
| `..._09.md` | Defender naming, express configuration, no storage workaround, ephemeral Cloud Shell, SSMS 22, skip note for Task 0. |
| `..._10.md` | `ADD MASKED WITH` syntax. New Task 3: `datetime()` mask and column-level `UNMASK`. |
| `..._11.md` | New page: Ignite 2026 outlook, previews labeled. |
| `masterdoc01.json`, `combined-masterdoc-labguide.json` | New page added at the end. `masterdoc02.json` needs no change. |
| `media/preferred-solution-architecture.png` | Redrawn. |

## Defect fixed in the old masking scripts

The old `ALTER COLUMN ... NVARCHAR(n) MASKED WITH` statements changed `CardNumber` and `LoginEmail` from NOT NULL to NULL. The new `ADD MASKED WITH` statements keep NOT NULL.

## Checked before the live test

On a local SQL Server 2019 instance: the lab backup restores (compatibility level 100, Service Broker off), the recovery model and Service Broker script, the `Game` insert, the log backup with checksum, and the card, email and `default()` masks.

## Lab 1 Exercise 1: live test result (2026-12-30)

Passed on SSMS 22, with these guide corrections:

- The assessment did not report Service Broker, because the database had the feature on but no queue or service. The script now creates a small order notification queue. The report then shows "Service Broker feature isn't supported in Azure SQL Database" as a blocking issue.
- The database owner was not valid, which stopped message delivery. The script now sets the owner to `sa`.
- SSMS runs on the JumpBox. The RDP steps to the SQL VM moved to Exercise 2 Task 1, where they are first needed.
- Labels and results updated to match SSMS 22. The report still marks Azure SQL Database as recommended, and the guide explains why.

## Lab 1 Exercise 2: live test result (2026-12-30)

Passed end to end: share, service account, checksum backup, online migration to `WideWorldImporters<ID>`, log backup, cutover, and the `Space Adventure` record found on SQL MI. Guide corrections:

- The integration runtime that the template installs has expired and cannot register. It was replaced by hand with version 5.72.9813.1.
- Wizard order, tab names, field names and defaults now match the portal. Answer **Yes** to "tracked in Azure": **No** fails because the source server is already registered.
- The wizard suggests `WideWorldImporters` as the target database, which already exists on the shared instance. The guide warns about it.
- Measured times: ready for cutover about 6 minutes after the start, log backup restored 12 minutes after it was taken, cutover about 5 minutes. The portal shows **Ready for cutover** before it finds the log backup, so the guide says to wait until both files are **Restored**.

## Lab 1 Exercises 3 and 4: live test result (2026-12-30)

Passed. The web app reads the migrated database: the home page and the Leaderboard page both load. Guide corrections:

- The JumpBox had Visual Studio without the web workload, so the project did not load. The workload was added by hand.
- The `WwiContext` and `WwiReadOnlyContext` app settings are not needed. The app works with the two connection strings only, so those two steps were removed. The strings already contain the login, so the learner changes only the server and database names.
- Publish steps: open Solution Explorer, change the target from the default **Azure Container Apps (Linux)**, and select **Finish**.
- Exercise 4 now names the subnet, `vnet-sqlmi--cus`, and warns about the two wrong subnets that the portal lists first. A Leaderboard check was added.
- The Lab 1 environment has no Validation tab. The four "it's time to validate" blocks were removed from Exercises 1 to 4.

## Lab 2 Exercises 1 and 2: live test result (2026-12-30)

All lab steps passed in a Lab 2 environment, on SSMS 22. The platform validations did not pass, see item 8 below. Guide corrections:

- Task 0 could not start at first: the template database `WideWorldImporters-Template` had been deleted from the shared instance. It was restored from a clean copy, and Task 0 then passed as written. The first restore point appeared about 6 minutes after the template was created. The restore itself took about 1 minute.
- The portal can keep showing old values: "No restore point available" in Task 0, and VA1219 in the findings list after the rescan. The guide now says to refresh the browser.
- Labels: **Sensitivity label**, **Findings** tab, **NationalIDNumber**, **Databases**, and the status **Healthy** for a passed check.
- The encryption keys query returns one row for each encrypted database on the shared instance, not always two.
- The `datetime("Y")` mask shows the year 2000. The column-level `UNMASK` works.
- The validations ask for **SQLDatabaseName**. The guide now says what to enter.

## To confirm in the live test

1. Lab 1 Ex 1: **done**, see above.
2. Lab 1 Ex 2: **done**, see above.
3. Lab 1 Ex 2, full backup with checksum from the SSMS dialog: **done**.
4. Lab 1 Ex 3: **done**, see above.
5. Lab 1 Ex 4: **done**, see above.
6. Lab 2 Ex 1: **done**, see above.
7. Lab 2 Ex 2: **done**, see above.
8. Lab 2 platform validations: **open**. The classification check failed twice, the first time with "Failed to obtain the jwt token", although all 35 columns were classified. The encryption and masking checks were not run. New validation scripts are planned. Lab 1 has none.

## Screenshots

- Lab 1 (Exercises 1 to 4): **done** on 2026-12-31. No `SCREENSHOT PENDING` comment is left. Portal pages were captured in the browser, and app windows were captured in the VMs.
- Retaken because the portal changed or an ID was readable: `resource-groups.png`, `resource-groups1.png`, `datamod9.png`, `dms1.png`, `EX2-task6-s17.png`, `app-service-configuration-menu.png`, `app-service-url.png`.
- Blurred, because the state cannot be repeated or the dialog did not change: `inr.png`, `datamod7.png`, `close.png`, `wwi-web-publish.png`, `datamod10.png`, `WwiReadOnlyContext1.png`, `dms2.png`, `EX2-task6-s4.png`, `EX2-task6-s10.png`, `datamod15.png`, `datamod16.png`, `remote-desktop-connection-identity-verification-sqlserver2008.png`.
- Text corrected while capturing: Exercise 2 opens SQL Server Configuration Manager from the Start menu folder, because search on the SQL VM returns no apps. The web app link is now called **Default domain**, not **URL**.
- Lab 2 (Exercises 1 and 2): **done**. Six images are new and three come from Lab 1. Retaken because the layout changed: `sql-mi-vulnerability-assessment-dashboard1.png`, `sql-mi-vulnerability-assessment-failed-va1219.png`, `sql-mi-vulnerability-assessment-passed-va1219-1.png`, `ssms-sql-mi-database-encryption-keys.png`, `ssms-sql-mi-database-encryption-keys-results.png`. The mouse pointer was removed from `3.png`.

## Main sources

- https://news.microsoft.com/events/ignite/2026/book-of-news/
- https://devblogs.microsoft.com/azure-sql/whats-new-across-microsoft-sql-at-microsoft-ignite-2026/
- https://learn.microsoft.com/ssms/migrate/migrate-sql-server-azure-sql
- https://learn.microsoft.com/azure/dms/dms-overview
- https://learn.microsoft.com/azure/app-service/overview-vnet-integration
- https://learn.microsoft.com/azure/defender-for-cloud/sql-azure-vulnerability-assessment-overview
- https://learn.microsoft.com/azure/azure-sql/database/dynamic-data-masking-overview
