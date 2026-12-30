## Exercise 2: Migrate the database to SQL MI

Duration: 60 minutes

In this exercise, you use [Azure Database Migration Service](https://learn.microsoft.com/azure/dms/dms-overview) (DMS) in the Azure portal to migrate the `WideWorldImporters` database to Azure SQL Managed Instance (SQL MI). The gamer information web application drives revenue, so you use an **online** migration. The source database stays available while DMS restores the backups, and downtime is limited to the cutover.

**Choose a migration method**

Microsoft offers several ways to move a database to SQL MI. This table shows why this lab uses DMS:

| Method | How it works | Source versions | Choose it when |
|---|---|---|---|
| **Azure DMS (online)**, used in this lab | Restores full and log backups from a network share or Azure Blob Storage, and you cut over in the portal | Check your version against the DMS documentation | You want a guided migration based on backups you already take |
| **Managed Instance link** | Replicates in near real time through a distributed availability group | SQL Server 2016 and later | You need the lowest downtime, or a readable copy on SQL MI during the migration |
| **Log Replay Service (LRS)** | Restores backups from Azure Blob Storage continuously | See the [LRS documentation](https://learn.microsoft.com/azure/azure-sql/managed-instance/log-replay-service-overview) for your version | You want scripted control over a log shipping migration |

> **What's new at Ignite 2026**: Managed Instance link support for Always On availability groups with multiple databases is generally available, so one link can replicate every database in a group.

**Choose a service tier**

WWI needs high availability. Two SQL MI options meet that need:

- **Business Critical**: For the highest performance, low-latency storage and a built-in readable replica. WWI's leaderboard page reads from that replica.
- **Next-gen General Purpose with zone redundancy**: Spreads the service across availability zones. Zone redundancy, and flexible memory for zone-redundant instances on premium-series hardware, became generally available at Ignite 2026.

To learn more, see [Azure SQL Managed Instance service tiers](https://learn.microsoft.com/azure/azure-sql/managed-instance/service-tiers-managed-instance-vcore).

### Task 1: Create an SMB network share on the **<inject key="SQLVM Name" enableCopy="false"/>** VM

In this task, you connect to the source VM and create an SMB network share on the <inject key="SQLVM Name" enableCopy="false"/> VM. DMS reads the backups of the `WideWorldImporters` database from this share.

1. On the **JumpBox** VM, navigate to the [Azure portal](https://portal.azure.com) and select **Resource groups** from the Azure services list.

   ![Resource groups is highlighted in the Azure services list.](media/datamod13.png "Azure services")

1. Select the **<inject key="Resource Group Name" enableCopy="false"/>** resource group from the list.

   ![The hands-on-lab resource group is highlighted in the list of resource groups.](./media/resource-groups1.png "Resource groups list")

1. In the list of resources for your resource group, select the **<inject key="SQLVM Name" enableCopy="false"/>** virtual machine.

   ![The source SQL VM in the resource list.](media/ig26-ex2-t1-r3.png "Resource list")

1. On the **Overview** page of the **<inject key="SQLVM Name" enableCopy="false"/>** VM, select **Connect (1)**, and then select **Connect (2)** from the menu.

   ![Connect and then Connect in the menu of the virtual machine.](media/ig26-ex2-t1-r4.png "Connect to the VM")

1. On the **Connect** page, select **Download RDP file**.

   ![The Download RDP file button is highlighted on the Connect page of the virtual machine.](media/E1T1S6-1809.png "Download RDP file")

1. Select **Keep** in the Downloads pop-up.

   ![The Keep button is highlighted in the Downloads pop-up.](media/datamod15.png "Keep the RDP file")

1. Select **Open file**.

   ![The Open file link is highlighted in the Downloads pop-up.](media/datamod16.png "Open file")

1. If a pop-up about RDP files appears, select the **I understand and want to allow RDP files to open on this device for my account (1)** checkbox, and then select **OK (2)**.

   ![The checkbox and the OK button are highlighted in the RDP pop-up.](media/E1T1S8-0701-1.png "Allow RDP files")

1. In the Remote Desktop Connection dialog, make sure that **Clipboard** is enabled, and then select **Connect**.

   ![The Connect button is highlighted in the Remote Desktop Connection dialog.](media/datamod17.png "Remote Desktop Connection")

1. Enter the following credentials when prompted, and then select **OK**:

   - **Username**: `sqlmiuser`
   - **Password**: `Password.1234567890`

      ![The credentials specified above are entered into the Enter your credentials dialog.](media/rdc-credentials-sql-2008.png "Enter your credentials")

1. Select **Yes** if you are told that the identity of the remote computer cannot be verified.

   ![The Yes button is highlighted in the Remote Desktop Connection identity warning.](./media/remote-desktop-connection-identity-verification-sqlserver2008.png "Remote Desktop Connection dialog")

1. On the **<inject key="SQLVM Name" enableCopy="false"/>** VM, open **File Explorer** from the taskbar.

1. Select **This PC**, open **Windows (C:)**, and then create a folder named **dms-backups**. If the folder already exists, use it as it is.

   ![The dms-backups folder on drive C.](media/ig26-ex2-t1-s2.png "dms-backups folder")

1. Right-click the **dms-backups (1)** folder, select **Give access to (2)**, and then select **Specific people... (3)**.

   ![Give access to and Specific people in the menu of the dms-backups folder.](media/ig26-ex2-t1-s3.png "Give access to")

1. In the **Network access** dialog, make sure that **sqlmiuser** is listed with **Read/Write** or **Owner** permission, and then select **Share**.

   ![The sqlmiuser account with Read/Write permission and the Share button.](media/ig26-ex2-t1-s4.png "Network access")

1. If the **Network discovery and file sharing** dialog appears, select **No, make the network that I am connected to a private network**.

1. Note the path of the shared folder, **\\\\<inject key="SQLVM Name" enableCopy="false"/>\dms-backups**, and then select **Done**.

   ![The path of the shared folder and the Done button.](media/ig26-ex2-t1-s6.png "Your folder is shared")

### Task 2: Change MSSQLSERVER service to run under sqlmiuser account

In this task, you use SQL Server Configuration Manager to run the SQL Server (MSSQLSERVER) service under the `sqlmiuser` account. The service can then write backups to the shared folder.

1. On the **<inject key="SQLVM Name" enableCopy="false"/>** VM, select **Start (1)**, expand the **Microsoft SQL Server 2022 (2)** folder, and then select **SQL Server 2022 Configuration Manager (3)**.

   ![Start, the Microsoft SQL Server 2022 folder and SQL Server 2022 Configuration Manager.](media/ig26-ex2-t2-s1.png "SQL Server 2022 Configuration Manager")

1. Select **SQL Server Services (1)**, right-click **SQL Server (MSSQLSERVER) (2)**, and then select **Properties (3)**.

   ![SQL Server Services, the SQL Server (MSSQLSERVER) service and Properties.](media/ig26-ex2-t2-s2.png "SQL Server service properties")

1. On the **Log On** tab, select **This account (1)**, and then enter the following:

   - **Account Name (2)**: `.\sqlmiuser`
   - **Password (3)**: `Password.1234567890`
   - **Confirm password (3)**: `Password.1234567890`

      ![The Log On tab with the sqlmiuser account name, the password fields and the OK button highlighted.](media/ig26-ex2-t2-s3.png "Log On tab")

1. Select **OK (4)**.

1. Select **Yes** in the **Confirm Account Change** dialog. The SQL Server service restarts.

   ![The Yes button in the Confirm Account Change dialog.](media/ig26-ex2-t2-s5.png "Confirm Account Change")

1. Check that **Log On As** for the SQL Server (MSSQLSERVER) service shows `.\sqlmiuser`, and that the state is **Running**.

   ![The SQL Server (MSSQLSERVER) service is running and Log On As shows .\sqlmiuser.](media/ig26-ex2-t2-s6.png "SQL Server Services")

1. Close SQL Server Configuration Manager.

### Task 3: Create a backup of the WideWorldImporters database

DMS does not take backups for you. It looks for database and transaction log backups in the network share. In this task, you use SSMS to write a full backup, with a checksum, to the folder that you shared.

1. Return to **SQL Server Management Studio 22** on the **JumpBox** VM. If the connection was lost when the service restarted, right-click the server in **Object Explorer** and select **Refresh**.

1. Expand **Databases**, right-click **WideWorldImporters (1)**, select **Tasks (2)**, and then select **Back Up... (3)**.

   ![The WideWorldImporters context menu with Tasks and Back Up highlighted.](media/ig26-ex2-t3-s2.png "Back Up")

1. In the **Back Up Database** dialog, make sure that **Backup type** is **Full (1)**. If a file is already listed under **Destination**, select it **(2)** and then select **Remove (3)**.

   ![The Back Up Database dialog with the Full backup type, the listed file and the Remove button highlighted.](media/ig26-ex2-t3-s3.png "Back Up Database")

1. Select **Add**. In the **Select Backup Destination** dialog, replace the text in **File name** with the following path **(1)**, and then select **OK (2)**:

   ```
   C:\dms-backups\WideWorldImporters.bak
   ```

   ![The Select Backup Destination dialog with the backup file path and the OK button highlighted.](media/ig26-ex2-t3-s4.png "Select Backup Destination")

   > **Note**: The path is on the source server, not on the JumpBox VM.

1. Select the **Media Options (1)** page, and then set the following:

   - Select **Back up to the existing media set (2)**, and then select **Overwrite all existing backup sets (3)**.
   - Under **Reliability**, select **Perform checksum before writing to media (4)**. DMS needs the checksum to check the backup.

      ![The Media Options page with the overwrite and checksum options and the OK button highlighted.](media/ig26-ex2-t3-s7.png "Media Options")

1. Select **OK (5)** to start the backup.

1. When the message says that the backup completed successfully, select **OK**.

   ![The message says that the backup of WideWorldImporters completed successfully.](media/ig26-ex2-t3-s9.png "Backup completed")

### Task 4: Retrieve SQL MI and source SQL Server VM connection information

In this task, you use Azure Cloud Shell to get the connection details of the source VM and of the SQL managed instance.

1. In the [Azure portal](https://portal.azure.com) on your **JumpBox** VM, select the **Cloud Shell** icon from the top menu.

   ![The Azure Cloud Shell icon is highlighted in the Azure portal's top menu.](media/cloud-shell-icon.png "Azure Cloud Shell")

1. Select **PowerShell**.

   ![In the Welcome to Azure Cloud Shell window, PowerShell is highlighted.](media/cloud-shell-select-powershell.png "Azure Cloud Shell")

1. In the **Getting started** pane, select **No storage account required (1)**, select your subscription **(2)**, and then select **Apply (3)**.

   ![No storage account required, the subscription, and Apply in the Getting started pane.](media/ig26-cloudshell-ephemeral.png "Cloud Shell getting started")

   > **Note**: This starts an ephemeral session. Cloud Shell deletes its files when the session ends, which is fine here because you only run commands.

1. Wait for the **PS Azure** prompt.

   ![The PS Azure prompt is displayed in Cloud Shell.](media/cloud-shell-ps-azure-prompt.png "Azure Cloud Shell")

1. Run the following command to get the public IP address of the source VM:

   ```PowerShell
   az vm list-ip-addresses -g "<inject key="Resource Group Name" enableCopy="false"/>" -n "<inject key="SQLVM Name" enableCopy="false"/>" --output table
   ```

1. Copy the value under **PublicIPAddresses** into a text editor, such as Notepad. Use it if DMS cannot reach the source server by name in Task 5.

   ![The PublicIPAddresses column in the command output.](media/ig26-ex2-t4-s6.png "Public IP address")

1. Run the following command to get the fully qualified domain name (FQDN) of the SQL managed instance:

   ```PowerShell
   az sql mi list --resource-group "SQLMI-Shared-RG" --query "[].fullyQualifiedDomainName" --output tsv
   ```

1. Copy the FQDN into the same text editor. You use it in Task 7 and in Exercise 3.

   ![The FQDN of the managed instance in the command output.](media/ig26-ex2-t4-s8.png "FQDN of the managed instance")

   > **Note**: If a command returns nothing or an authorization error, run `az account list --output table`, and then select the lab subscription with `az account set --subscription "<your-subscription-id>"`.

### Task 5: Create and run an online data migration project

In this task, you register a self-hosted integration runtime with DMS, and then start the online migration from the Azure portal. The integration runtime runs on the JumpBox VM. It reads the backups from the network share and uploads them to an Azure Storage account, from where they are restored to SQL MI.

**Register the integration runtime**

1. On the **JumpBox** VM, in the Azure portal, open the **<inject key="Resource Group Name" enableCopy="false"/>** resource group, and then select **wwi-dms**.

   ![The wwi-dms Azure Database Migration Service is highlighted in the resource group.](media/dms1.png "wwi-dms")

1. Under **Settings**, select **Integration runtime (1)**, and then select **Configure integration runtime (2)**.

   ![Integration runtime in the menu and Configure integration runtime in the toolbar.](media/ig26-ex2-t5-s2.png "Integration runtime")

1. Copy one of the **authentication keys**. The integration runtime is already installed on the JumpBox VM, so you do not need to download it. Use the **Copy** icon, not the circular arrow, which generates a new key.

   ![The Copy icons next to the authentication keys.](media/ig26-ex2-t5-s3.png "Authentication keys")

1. On the **JumpBox** VM, search for **Microsoft Integration Runtime (1)** in the taskbar, and then open it **(2)**.

   ![Microsoft Integration Runtime is highlighted in the Windows search results.](media/irt.png "Microsoft Integration Runtime")

   > **Note**: If you do not find it, search for **Integration Runtime** instead.

1. Paste the authentication key, and then select **Register**.

   ![The authentication key is entered and the Register button is highlighted.](media/Ex2-Task5-S10.png "Register Integration Runtime")

1. Keep the default node name, and then select **Finish**.

   ![The Finish button is highlighted on the New Integration Runtime (Self-hosted) Node page.](media/inr.png "New Integration Runtime node")

1. Wait until the message says that the node has been registered successfully, and then select **Close**.

   ![The message confirms that the Integration Runtime (Self-hosted) node has been registered successfully.](media/Ex2-Task5-S11b.png "Integration Runtime registered")

1. Return to **Integration runtime** in the Azure portal, and select **Refresh** until the node is listed as **Online**. This can take a few minutes.

   ![The JumpBox node with the status Online.](media/ig26-ex2-t5-s8.png "Integration runtime online")

**Start the migration**

1. In **wwi-dms**, select **Overview (1)**, and then select **New Migration (2)**.

   ![Overview in the menu and New Migration in the toolbar.](media/ig26-ex2-t5-m1.png "New Migration")

1. In **Select new migration scenario**, set the following. Check the storage location and the migration mode, because the defaults are different. Then scroll down and choose **Select (5)**:

   - **Source server type (1)**: **SQL Server**
   - **Target server type (2)**: **Azure SQL Managed Instance**
   - **Backup file storage location (3)**: **Network file share**
   - **Migration mode (4)**: **Online**

      ![The source, target, storage location and migration mode, and the Select button.](media/ig26-ex2-t5-m2.png "Select new migration scenario")

      > **Note**: If **Select** is not available, the integration runtime is not registered or not online yet. Go back to the previous steps and check its status.

1. On the **Source details** tab, enter the following, and then select **Next: Connect to source SQL Server**:

   - **Is your source SQL Server instance tracked in Azure?**: **Yes**
   - **Subscription**: Keep the lab subscription.
   - **Resource group**: **<inject key="Resource Group Name" enableCopy="false"/>**
   - **Location**: **Central US**
   - **SQL Server Instance**: **<inject key="SQLVM Name" enableCopy="false"/>**. Do not select the entries that end with **MSAS16_MSSQLSERVER** or **SSIS_2022**, because they are not the database engine.

   > **Note**: Azure already tracks this SQL Server instance. If you select **No**, the wizard shows the error *SQL Server instance already exists with same name*.

   ![The completed Source details tab and the Next button.](media/ig26-ex2-t5-m3.png "Source details")

1. On the **Connect to source SQL Server** tab, enter the following, and then go to the next tab:

   - **Source server name**: <inject key="SQLVM Name" />
   - **Authentication type**: **Windows Authentication**. The default is SQL Authentication.
   - **User name**: **<inject key="SQLVM Name" enableCopy="false"/>\sqlmiuser**
   - **Password**: `Password.1234567890`
   - **Encrypt connection**: Keep the checkbox selected.
   - **Trust server certificate**: Select the checkbox.

      ![The completed Connect to source SQL Server tab.](media/ig26-ex2-t5-m4.png "Connect to source SQL Server")

      > **Note**: The wizard tests the connection when you go to the next tab. This can take one to two minutes. If the connection fails by name, use the public IP address that you copied in Task 4.

1. On the **Select migration target** tab, make sure that your subscription, the **SQLMI-Shared-RG** resource group and the **sqlmi--cus** managed instance are selected, and then go to the next tab.

   ![The SQLMI-shared-RG resource group and the sqlmi--cus managed instance.](media/ig26-ex2-t5-m6.png "Select migration target")

1. On the **Select databases for migration** tab, select the **WideWorldImporters** database, and then go to the next tab.

   ![The WideWorldImporters database is selected.](media/ig26-ex2-t5-m5.png "Select databases for migration")

1. On the **Configure database settings** tab, enter the following:

   - **Windows user account with read access to the network share location (1)**: **<inject key="SQLVM Name" enableCopy="false"/>\sqlmiuser**
   - **Password (2)**: `Password.1234567890`
   - **Resource group (3)**: **<inject key="Resource Group Name" enableCopy="false"/>**
   - **Storage account details (4)**: **sqlmistore<inject key="Suffix" enableCopy="false"/>**
   - **Target database (5)**: **WideWorldImporters<inject key="Suffix" enableCopy="false"/>**
   - **Network share path (6)**: **\\\\<inject key="SQLVM Name" enableCopy="false"/>\dms-backups**

      ![The share user, password, storage account, target database and network share path.](media/ig26-ex2-t5-m7.png "Configure database settings")

      > **Important**: The managed instance is shared, and the wizard suggests **WideWorldImporters** as the target database. Make sure that the target database name ends with **<inject key="Suffix" enableCopy="false"/>**, so that it does not clash with the database of another learner.

1. On the **Database migration summary** tab, review the details, and then select **Start migration**.

   ![The migration summary and the Start migration button.](media/ig26-ex2-t5-m8.png "Database migration summary")

1. On the **wwi-dms** page, select the **Migrations** tab. Select **Refresh** until the migration status is **Ready for cutover**. This can take several minutes.

   ![The migration is listed on the Migrations tab with the status Ready for cutover.](media/dms2.png "Migrations")

### Task 6: Perform migration cutover

In an online migration, DMS keeps watching the network share for new log backups until you complete the cutover. In this task, you add a record to the source database, back up the transaction log, and then cut over to SQL MI.

1. On the **Migrations** tab of **wwi-dms**, select **<inject key="SQLVM Name" enableCopy="false"/>** under **Source name**.

1. Check that the status of `WideWorldImporters.bak` is **Restored**.

   ![The WideWorldImporters.bak file is listed with the status Restored.](media/EX2-task6-s4.png "Backup file restored")

1. Return to SSMS on the **JumpBox** VM, select **New Query**, paste the following script **(1)**, and then select **Execute (2)**. The script adds a record to the `Game` table, and the **Messages** tab shows **1 row affected (3)**.

   ```SQL
   USE WideWorldImporters;
   GO

   INSERT [dbo].[Game] (Title, Description, Rating, IsOnlineMultiplayer)
   VALUES ('Space Adventure', 'Explore the universe with our newest online multiplayer gaming experience. Build custom rocket ships and take off for the stars in an infinite open-world adventure.', 'T', 1)
   ```

   ![The insert script and the Execute button in SSMS, with one row affected.](media/ig26-ex2-t6-s3.png "Insert a record")

1. Select **New Query** again, paste the following script **(1)**, and then select **Execute (2)**. The script backs up the transaction log to the network share. Wait for the message that **BACKUP LOG** completed successfully **(3)**.

   ```SQL
   USE master;
   GO

   BACKUP LOG WideWorldImporters
   TO DISK = 'c:\dms-backups\WideWorldImportersLog.trn'
   WITH CHECKSUM
   GO
   ```

   ![The log backup script and the Execute button in SSMS, with the backup completed.](media/ig26-ex2-t6-s4.png "Back up the transaction log")

1. Return to the migration in the Azure portal, and select **Refresh**. The **WideWorldImportersLog.trn** file appears in the list.

   ![The WideWorldImportersLog.trn file is listed after a refresh.](media/EX2-task6-s10.png "Transaction log backup")

   > **Note**: DMS scans the network share periodically, so it can take around 10 minutes until the file appears. Select **Refresh** about once a minute. You do not need to repeat the backup.

1. Keep selecting **Refresh** until the status of **WideWorldImportersLog.trn** is **Restored**. This can take a few more minutes.

   > **Important**: The migration status is **Ready for cutover** even before DMS finds the log backup. Do not complete the cutover until both files are **Restored**. Otherwise, the record that you added is not migrated.

   ![Both backup files with the status Restored.](media/ig26-ex2-t6-s6.png "Both files restored")

1. Select **Complete cutover**.

   ![Complete cutover in the toolbar of the migration details page.](media/ig26-ex2-t6-s7.png "Complete cutover")

1. In the **Complete cutover** pane, verify that **Log backups pending restore** is `0`. Scroll down, select **I confirm there are no additional log backups to provide and want to complete cutover (1)**, and then select **Complete cutover (2)**.

   ![The confirmation checkbox and the Complete cutover button.](media/ig26-ex2-t6-s8.png "Complete cutover pane")

1. Return to the **Migrations** tab, and select **Refresh** until the migration status is **Succeeded**. This takes about five minutes.

   ![The migration is listed with the status Succeeded.](media/EX2-task6-s17.png "Migration succeeded")

1. You have migrated the `WideWorldImporters` database to Azure SQL Managed Instance.

### Task 7: Verify database and transaction log migration

In this task, you connect to the SQL MI database using SSMS and check the migrated data.

1. Return to SSMS on the **JumpBox** VM. In **Object Explorer**, select **Connect (1)**, and then select **Database Engine... (2)**.

   ![The Connect menu in Object Explorer with Database Engine selected.](media/ig26-ex2-t7-s1.png "Connect to Database Engine")

1. In the **Connect** dialog, enter the following, and then select **Connect (6)**:

   - **Server name (1)**: Enter the FQDN of the SQL managed instance that you copied in Task 4.
   - **Authentication (2)**: Select **SQL Server Authentication**.
   - **User name (3)**: Enter `contosoadmin`
   - **Password (4)**: Enter `IAE5fAijit0w^rDM`
   - **Encrypt (5)**: **Mandatory**

      ![The Connect dialog in SSMS with the SQL managed instance details entered.](media/ig26-ssms22-connect-mi.png "Connect to SQL MI")

1. The SQL MI connection appears below the source server connection. Expand **Databases (1)**, and select the **WideWorldImporters<inject key="Suffix" enableCopy="false"/> (2)** database.

   ![The migrated database under the SQL MI connection in Object Explorer.](media/ig26-ex2-t7-s3.png "Migrated database on SQL MI")

1. Keep that database selected so that the query runs on SQL MI. Select **New Query**, paste the following script **(1)**, and then select **Execute (2)**.

   ```SQL
   USE WideWorldImporters<inject key="Suffix" enableCopy="false"/>;
   GO

   SELECT * FROM Game;
   ```

1. Review the records in the `Game` table. The `Space Adventure` game **(3)** is there, although you added it after the migration started.

   ![The query results with the Space Adventure row.](media/ig26-ex2-t7-s5.png "Space Adventure on SQL MI")

1. You no longer need the **<inject key="SQLVM Name" enableCopy="false"/>** VM in this lab. Close any open windows and sign out of the VM. You use the JumpBox VM for the remaining tasks.


**Summary:**
In this exercise, you migrated the `WideWorldImporters` database to Azure SQL Managed Instance with Azure Database Migration Service in the Azure portal. You created a network share and a checksum backup, registered a self-hosted integration runtime, ran an online migration, and completed the cutover with minimal downtime.
