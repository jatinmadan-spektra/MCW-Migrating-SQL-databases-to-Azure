## Exercise 1: Perform database assessments

Duration: 30 minutes

In this exercise, you use the migration component in **SQL Server Management Studio (SSMS) 22** to assess the `WideWorldImporters` database. One assessment compares the Azure SQL targets side by side, so you can see why Azure SQL Database does not fit WWI's database as it is today, and why Azure SQL Managed Instance (SQL MI) does.

> **Note**: Earlier versions of this lab used Azure Data Studio and Data Migration Assistant. Microsoft retired Data Migration Assistant on July 16, 2025 and Azure Data Studio on February 28, 2026. The **Hybrid and Migration** workload in SSMS 22 now provides the assessment.

### Task 1: Connect to the WideWorldImporters database on the source SQL Server VM

In this task, you connect to the source SQL Server from the **JumpBox** VM and prepare the `WideWorldImporters` database for migration.

1. On the **JumpBox** VM, select **Start (1)**, type **SQL Server Management Studio (2)**, and then select **SQL Server Management Studio 22 (3)**.

   ![Start, the search text and SQL Server Management Studio 22 in the search results.](media/ig26-ex1-t1-s1.png "Open SSMS 22")

   > **Note**: The first start can take a minute. If SSMS asks you to sign in with an account, select **Skip and add accounts later**. This lab does not need a signed-in SSMS.

1. In the **Connect** dialog, enter the following, and then select **Connect (5)**:

   - **Server Name (1)**: <inject key="SQLVM Name" />
   - **Authentication (2)**: **Windows Authentication**
   - **Encrypt (3)**: **Mandatory**
   - **Trust Server Certificate (4)**: Select the checkbox. The source server uses a self-signed certificate.

      ![The server name, authentication, encryption, Trust Server Certificate and Connect in the Connect window.](media/ig26-ex1-t1-s2.png "Connect to the source server")

1. In **Object Explorer**, expand **Databases** and verify that the `WideWorldImporters` database is listed.

   ![The WideWorldImporters database under Databases in Object Explorer.](media/ig26-ex1-t1-s3.png "WideWorldImporters database")

1. Select **New Query** from the toolbar, and then paste the SQL script below into the query window. The script sets the recovery model to FULL, which online migration needs, and enables Service Broker. It also creates a small order notification queue, which stands for the messaging that WWI runs in this database.

    ```sql
    USE master;
    GO

    -- Set a valid owner. Service Broker cannot deliver messages without one.
    ALTER AUTHORIZATION ON DATABASE::WideWorldImporters TO sa;
    GO

    -- Update the recovery model of the database to FULL and enable Service Broker
    ALTER DATABASE WideWorldImporters SET
    RECOVERY FULL,
    ENABLE_BROKER WITH ROLLBACK IMMEDIATE;
    GO

    USE WideWorldImporters;
    GO

    -- Create the order notification queue and service
    IF OBJECT_ID('dbo.OrderNotificationQueue') IS NULL
        CREATE QUEUE dbo.OrderNotificationQueue;
    GO
    IF NOT EXISTS (SELECT 1 FROM sys.services WHERE name = 'OrderNotificationService')
        CREATE SERVICE OrderNotificationService
        ON QUEUE dbo.OrderNotificationQueue ([DEFAULT]);
    GO

    -- Create the procedure that sends a notification
    CREATE OR ALTER PROCEDURE dbo.SendOrderNotification @Message nvarchar(max)
    AS
    BEGIN
        SET NOCOUNT ON;
        DECLARE @h uniqueidentifier;
        BEGIN DIALOG CONVERSATION @h
            FROM SERVICE OrderNotificationService
            TO SERVICE 'OrderNotificationService'
            WITH ENCRYPTION = OFF;
        SEND ON CONVERSATION @h (@Message);
    END
    GO

    -- Confirm the settings and the compatibility level
    SELECT name, compatibility_level, recovery_model_desc, is_broker_enabled
    FROM sys.databases
    WHERE name = 'WideWorldImporters';
    ```

1. Select **Execute** from the toolbar. In the results, confirm these values:

   - **compatibility_level**: `100`, the level of SQL Server 2008 and 2008 R2
   - **recovery_model_desc**: `FULL`
   - **is_broker_enabled**: `1`

      ![The query results with compatibility level 100, recovery model FULL and broker enabled 1.](media/ig26-ex1-t1-s5.png "Query results")

### Task 2: Perform assessment for migration to Azure SQL Database

In this task, you run the assessment in SSMS 22 and review the results for **Azure SQL Database**. The report lists the compatibility issues between the source database and each Azure SQL target.

1. In **Object Explorer**, right-click the **<inject key="SQLVM Name" enableCopy="false"/> (1)** server, and then select **Migrate SQL Server (2)**.

   ![The source server and Migrate SQL Server in its menu.](media/ig26-ex1-t2-s1.png "Migrate SQL Server")

   > **Note**: If **Migrate SQL Server** is missing, open **Visual Studio Installer** on the VM, select **Modify** for SSMS 22, select the **Hybrid and Migration** workload, and then select **Modify**.

1. On the **Migration** page, under **Migration assessment**, scroll down and select **Run assessment**.

   ![The Run assessment button on the Migration page.](media/ig26-ex1-t2-s2.png "Run assessment")

1. Wait until the assessment completes, which takes less than a minute. The **Azure SQL migration assessment report** opens in the browser.

   > **Note**: SSMS assesses all user databases on the server. If you want to open the report again later, select **View assessment history** on the **Migration** page.

1. In the report, scroll to **Assessment result**. It compares **Azure SQL Database**, **Azure SQL Managed Instance** and **SQL Server on Azure VM** by estimated monthly cost, migration readiness and minimum target configuration. **Azure SQL Database** shows **Ready with conditions**, and the other two targets show **Ready**.

   ![The assessment result compares the three Azure SQL targets.](media/ig26-ex1-t2-s4.png "Assessment result")

   > **Note**: The prices in the report are estimates, and they can differ from the ones in the screenshot.

1. Under **Azure SQL Database**, select **Remediate issue - 1**. On the **Readiness findings** tab, scroll to **Database readiness findings**.

   ![The Service Broker blocking issue under Database readiness findings.](media/ig26-ex1-t2-s5.png "Database readiness findings")

   > The report lists **Service Broker feature isn't supported in Azure SQL Database** as a **Blocking issue**. WWI uses Service Broker for messaging and cannot rework that part of its application now, so Azure SQL Database is not an option without changes to the database.

   > **Note**: The report still marks Azure SQL Database as **Recommended**, because it also weighs cost, operational ease and scaling ease. Read the findings before you follow a recommendation. A blocking issue has to be fixed before the database can move to that target.

### Task 3: Perform assessment for migration to Azure SQL Managed Instance

With one platform as a service (PaaS) option ruled out, you now review the results of the same assessment for **Azure SQL Managed Instance**.

1. At the top of the report, select **Migration targets** to return to the comparison. Under **Azure SQL Managed Instance**, select **View details**.

   ![View details under Azure SQL Managed Instance.](media/ig26-ex1-t3-s1.png "View details")

1. On the **Database readiness** tab, confirm that `WideWorldImporters` is **Ready**, with no warnings and no issues.

   ![WideWorldImporters is ready on the Database readiness tab.](media/ig26-ex1-t3-s2.png "Database readiness")

1. Select the **Readiness findings** tab. There is one instance-level warning about trace flags, and Service Broker is not reported.

   > **Note**: Trace flags are settings of the source server. They do not move with the database, so this warning does not stop the migration.

1. Select the **Target configuration** tab, and review the recommended service tier, compute and storage. Expand **Recommendation reason** to see why this configuration was chosen.

   ![The Target configuration tab and Recommendation reason.](media/ig26-ex1-t3-s4.png "Target configuration")

1. The database, including Service Broker, can move to SQL MI as it is. SQL MI has near 100% compatibility with the SQL Server database engine, so WWI gets a fully managed database without redesigning its application.

1. Minimize the report. Keep SSMS open, because you use it again in the next exercise.


**Summary:**
In this exercise, you prepared the `WideWorldImporters` database and assessed it with the SSMS 22 migration component. The assessment ruled out Azure SQL Database because of Service Broker, and confirmed Azure SQL Managed Instance as the target.
