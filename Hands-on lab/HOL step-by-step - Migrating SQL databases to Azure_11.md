## What's next: SQL modernization after Ignite 2026

Duration: 5 minutes (reading only)

You assessed, migrated and connected one database. This page lists the Microsoft Ignite 2026 updates that matter when WWI plans the rest of its game databases. There are no steps to perform here.

### Available now

| Update | What it means for WWI |
|---|---|
| **Managed Instance link for multi-database availability groups** | One link can replicate every database in an Always On availability group. WWI hosts five game databases on one instance, so it does not need a separate link for each. The source must be SQL Server 2016 or later. |
| **Zone-redundant Next-gen General Purpose tier** | SQL MI can survive the loss of a datacenter without the Business Critical tier. On premium-series hardware, memory can be adjusted without adding vCores. |
| **Azure Catalyst** | The successor to Azure Migrate. It brings discovery, assessment and migration planning for servers, databases and applications into one place. |
| **Database Hub in Microsoft Fabric** | One place to discover, monitor and manage databases across Azure, Fabric, on-premises environments and other clouds. |

### In preview

Preview features can change, and are not meant for production workloads.

| Update | What it means for WWI |
|---|---|
| **Agentic assessment and migration as optimization in Database Hub** | Use Copilot to view readiness at scale, start assessments and spot migration opportunities. |
| **Migration waves with Azure DMS runbooks in Azure Catalyst** | Group databases into waves and run each wave with DMS. |
| **Azure SQL Database container** | Developers can run the Azure SQL Database engine locally, without a subscription. |

### Learn more

- [What's new across Microsoft SQL at Microsoft Ignite 2026](https://devblogs.microsoft.com/azure-sql/whats-new-across-microsoft-sql-at-microsoft-ignite-2026/)
- [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- [Migrate SQL Server to Azure SQL with SSMS](https://learn.microsoft.com/ssms/migrate/migrate-sql-server-azure-sql)
- [SQL Server migration in Azure Arc to Azure SQL Managed Instance](https://learn.microsoft.com/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance)
- [Managed Instance link overview](https://learn.microsoft.com/azure/azure-sql/managed-instance/managed-instance-link-feature-overview)
