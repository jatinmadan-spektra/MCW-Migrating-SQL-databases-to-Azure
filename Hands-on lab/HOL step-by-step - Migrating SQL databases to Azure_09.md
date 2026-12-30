# Exercise 1: Improve database security posture with Data Discovery and Classification and Microsoft Defender for Azure SQL

### Estimated Duration: 30 minutes

In this exercise, you are able to set up some of the advanced security features of SQL MI and explore some of the security benefits that come with running your database in Azure. [Microsoft Defender for Azure SQL](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-sql-introduction), part of Microsoft Defender for Cloud, provides advanced SQL security capabilities, including functionality for surfacing and mitigating potential database vulnerabilities and detecting anomalous activities that could indicate a threat to your database. Also, [Data Discovery and Classification](https://learn.microsoft.com/azure/azure-sql/database/data-discovery-and-classification-overview) allows you to discover and classify sensitive data within the database.

## Task 0: Create your database

In this task, you create your own copy of the **WideWorldImporters** database on the shared SQL Managed Instance by restoring it from a template database. You use this database for the rest of the lab.

> **Note**: Skip this task if you already have a **WideWorldImporters<inject key="Suffix" enableCopy="false"/>** database on the managed instance, because you migrated it in an earlier exercise of this lab. Go to Task 1.

1. Search and select **Resource groups**.

1. On the **Resource groups** page, select the resource group **SQLMI-shared-RG** from the list.

   ![](media/gt-sql-l2-3.png)

1. On the **SQLMI-shared-RG** resource group page, select the SQL Managed Instance named **sqlmi--cus** from the list of resources.

   ![](media/gt-sql-l2-4.png)

1. On the **Overview** page, scroll down to **Managed Instance databases**, enter **WideWorldImporters-Template** in the filter box **(1)**, and then select **WideWorldImporters-Template (2)**.

   ![](media/Ex1-Task0-S1.png)

1. On the **WideWorldImporters-Template** page, select **Restore (1)** from the toolbar.

   ![](media/Ex1-Task0-S2.png)

1. On the **Basics** tab of **Create Azure SQL Managed Database**, leave **Subscription**, **Resource group** and **Managed instance** as they are, enter **WideWorldImporters<inject key="Suffix" enableCopy="false"/> (1)** as the **Database name**, and then select **Next : Data source (2)**.

   ![](media/Ex1-Task0-S3.png)

1. On the **Data source** tab, make sure **Point-in-time restore (1)** is selected.

   ![](media/Ex1-Task0-S4.png)

1. Scroll down, confirm **Managed database** is **WideWorldImporters-Template (1)**, keep the default **Restore point (UTC) (2)**, and then select **Review + create (3)**.

   ![](media/Ex1-Task0-S5.png)

   > **Note:** If **No restore point available** is shown, wait about five minutes, close the page, refresh the browser, and then start again from step 5. Without the refresh, the portal can keep showing the old value.

1. On the **Review + create** tab, confirm the **Database name** is **WideWorldImporters<inject key="Suffix" enableCopy="false"/> (1)**, and then select **Create (2)**.

   ![](media/Ex1-Task0-S6.png)

1. Wait until **Your deployment is complete (1)** is shown (about 1 to 5 minutes), and then select **Go to resource (2)**.

   ![](media/Ex1-Task0-S7.png)

1. Confirm the managed database **WideWorldImporters<inject key="Suffix" enableCopy="false"/> (1)** opens and its **Status** is **Online**.

   ![](media/Ex1-Task0-S8.png)

## Task 1: Configure Data Discovery and Classification

In this task, you review the [Data Discovery and Classification](https://learn.microsoft.com/azure/azure-sql/database/data-discovery-and-classification-overview) feature of Azure SQL. Data Discovery & Classification introduces a new tool for discovering, classifying, labeling, and reporting the sensitive data in your databases. It introduces a set of advanced services, forming a new SQL Information Protection paradigm aimed at protecting the data in your database, not just the database. Discovering and classifying your most sensitive data (e.g., business, financial, healthcare) can play a pivotal role in your organizational information protection stature.

1. Search and select **Resource groups**.

1. On the **Resource groups** page, select the resource group **SQLMI-shared-RG (1)** from the list.

   ![](media/gt-sql-l2-3.png)

1. On the **SQLMI-shared-RG** resource group page, select the SQL Managed Instance named **sqlmi--cus (1)** from the list of resources.

   ![](media/gt-sql-l2-4.png)

1. On the **Overview (1)** page of the SQL Managed Instance, select the managed database **WideWorldImporters<inject key="Suffix" enableCopy="false"/> (2)** that you created in Task 0.

   ![](media/sqlmi1.png)

1. On the **WideWorldImporters<inject key="Suffix" enableCopy="false"/>** Managed database blade, select **Data Discovery & Classification** from the left-hand menu.

   ![](media/sqlmi2.png)

1. In the **Data Discovery & Classification** blade, select the info link with the message **Currently database is using SQL Information Protection policy. Found 35 columns with classification recommendations**.

   ![The recommendations link on the Data Discovery & Classification blade is highlighted.](media/datamod12.png "Data Discovery & Classification")

1. Look over the list of recommendations to get a better understanding of the types of data and classifications that can be assigned, based on the built-in classification settings. In the list of classification recommendations, select the recommendation for the **Sales - CreditCard - CardNumber** field.

   ![](media/gt-sql-l2-6.png)

1. Due to the risk of exposing credit card information, WWI would like a way to classify it as highly confidential, not just **Confidential**, as the recommendation suggests. To correct this, select **+ Add classification** at the top of the Data Discovery & Classification blade.

   ![The +Add classification button is highlighted in the toolbar.](media/ex9-task1-step5.png "Data Discovery & Classification")

1. Quickly expand the **Sensitivity label** field and review the various built-in labels from which you can choose. You can also add custom labels, should you desire.

   ![The list of built-in Sensitivity labels is displayed.](media/ads-data-discovery-and-classification-sensitivity-labels.png "Data Discovery & Classification")

1. In the Add classification dialog, enter the following:

   - **Schema name**: Select **Sales (1)**.
   - **Table name**: Select **CreditCard (2)**.
   - **Column name**: Select **CardNumber (nvarchar) (3)**.
   - **Information type**: Select **Credit Card (4)**.
   - **Sensitivity label**: Select **Highly Confidential (5)**.
   - Select **Add classification (6)**.

      ![](media/gt-sql-l2-7.png)

1. Notice that the **Sales - CreditCard - CardNumber** field disappears from the recommendations list, and the number of recommendations drops by 1.

1. Select **Save** on the toolbar of the Data Classification window. The save usually takes a few seconds.

   ![](media/gt-sql-l2-8.png)

1. Other recommendations you can review are the **HumanResources - Employee** fields for **NationalIDNumber** and **BirthDate**. Note that the recommendation service flagged these fields as **Confidential - GDPR**. WWI maintains data about gamers from around the world, including Europe, so having a tool that helps them discover data that may be relevant to GDPR compliance is very helpful.

   ![GDPR information is highlighted in the list of recommendations](media/ads-data-discovery-and-classification-recommendations-gdpr.png "Data Discovery & Classification")

1. Check the **Select all (1)** checkbox at the top of the list to select all the remaining recommended classifications, and then select **Accept selected recommendations (2)**.

   ![](media/gt-sql-l2-9.png)

1. Select **Save** on the toolbar of the Data Classification window. The save usually takes a few seconds.

   ![](media/gt-sql-l2-10.png)

1. When the save completes, select the **Overview** tab on the Data Discovery & Classification blade to view a report with a full summary of the database classification state.

   ![](media/gt-sql-l2-11.png)

>**Congratulations** on completing the Task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you have successfully validated the lab. If you are asked for **SQLDatabaseName**, enter **WideWorldImporters<inject key="Suffix" enableCopy="false"/>**.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com.

   <validation step="6f40a664-2ac0-4d45-ad5a-5e00a2153e26" />

## Task 2: Review a SQL vulnerability assessment in Microsoft Defender for Cloud

In this task, you run a vulnerability assessment on the `WideWorldImporters` database and remediate one of its findings. [SQL vulnerability assessment](https://learn.microsoft.com/azure/defender-for-cloud/sql-azure-vulnerability-assessment-overview) is part of Microsoft Defender for Azure SQL. It shows the security state of the database and gives steps to resolve each issue.

> **Note**: The managed instance uses the **express configuration** of vulnerability assessment. Microsoft Defender for Cloud stores the scan results, so you do not need a storage account.

1. On the **Microsoft Defender for Cloud** blade of the **WideWorldImporters<inject key="Suffix" enableCopy="false"/>** managed database, click **View database vulnerability summary** to open the Vulnerability Assessment blade.

   ![](media/sqlmi3.png)
      
1. On the Vulnerability Assessment blade, select **Scan** on the toolbar.

   ![](media/gt-sql-l2-13.png)

1. When the scan completes, a dashboard displaying the number of failing and passing checks, along with a breakdown of the risk summary by severity level is displayed.

   ![The Vulnerability Assessment dashboard is displayed.](media/sql-mi-vulnerability-assessment-dashboard1.png "Vulnerability Assessment dashboard")

1. In the scan results, take a few minutes to browse both the Failed and Passed checks, and review the types of checks that are performed. On the **Findings** tab, locate the security check for **Transparent data encryption**. This check has an ID of **VA1219**.

   ![The VA1219 finding for Transparent data encryption is highlighted.](media/sql-mi-vulnerability-assessment-failed-va1219.png "Vulnerability assessment")

1. Select the **VA1219** finding to view the detailed description.

   ![The details of the VA1219 - Transparent data encryption should be enabled finding are displayed with the description, impact, and remediation fields highlighted.](media/sql-mi-vulnerability-assessment-failed-va1219-details1.png "Vulnerability Assessment")

   > The details for each finding provide more insight into the reason for the finding. Of note are fields describing the finding, the impact of the recommended settings, and details on remediation for the finding.

1. You will now act on the recommended remediation steps for the finding and enable [Transparent Data Encryption](https://learn.microsoft.com/azure/azure-sql/database/transparent-data-encryption-tde-overview) for the `WideWorldImporters` database. To accomplish this, you use SSMS on the **JumpBox** VM. First, you get the name of the managed instance.

   > **Note**: Transparent data encryption (TDE) is on by default for new databases, but a database that is restored or migrated from an unencrypted source stays unencrypted until you turn TDE on. That is why this database has the finding. TDE helps protect the database against malicious offline activity. It performs real-time encryption and decryption of the database, associated backups, and transaction log files at rest without requiring changes to the application.

1. In the **Search resources, services, and docs (1)** box at the top, type **Virtual machines** and select **Virtual machines (2)** from the search results.

   ![](media/gt-sql-l2-26.png)

1. On the **Virtual machines** page, verify that your virtual machines are listed under the **Azure Labs (1)** subscription. This is your default subscription and should be used throughout the lab whenever a subscription field is required.

   ![](media/gt-sql-l2-27.png)

1. Select the **Azure Cloud Shell** icon from the top menu.

   ![](media/gt-sql-l2-14.png)

1. In the Cloud Shell window that opens at the bottom of your browser window, select **PowerShell**.

   ![](media/gt-sql-l2-15.png)

1. In the **Getting started** pane, select **No storage account required (1)**, select the subscription **(2)**, and then select **Apply (3)**. This starts an ephemeral session, which does not need a storage account.

   ![No storage account required, the subscription, and Apply in the Getting started pane.](media/ig26-cloudshell-ephemeral.png "Cloud Shell getting started")

1. After a moment, a message is displayed that you have successfully requested a Cloud Shell, and you are presented with a PS Azure prompt.

   ![In the Azure Cloud Shell dialog, a message is displayed that requesting a Cloud Shell succeeded, and the PS Azure prompt is displayed.](media/cloud-shell-ps-azure-prompt.png "Azure Cloud Shell")

1. In the Cloud Shell, set your default subscription to the same **Azure Labs subscription** that you verified earlier with your virtual machines by running the following command:

   ```PowerShell
   az account set --subscription "<your-subscription-name>"
   ```

   ![](media/gt-sql-l2-20.png)

1. At the prompt, retrieve information about SQL MI in the SQLMI-Shared-RG resource group by entering the following PowerShell command.

   ```PowerShell
   $resourceGroup = "SQLMI-Shared-RG"
   az sql mi list --resource-group $resourceGroup
   ```

   ![](media/gt-sql-l2-21.png)

1. Within the above command's output, locate and copy the value of the `fullyQualifiedDomainName` property. Paste the value into a Notepad.

   ![](media/gt-sql-l2-22.png)

1. On the **JumpBox** VM, open **SQL Server Management Studio 22** from the Start menu. If SSMS asks you to sign in with an account, select **Skip and add accounts later**.

   ![Start, the search text and SQL Server Management Studio 22 in the search results.](media/ig26-ex1-t1-s1.png "Open SSMS 22")

1. In the **Connect** dialog, enter the following, and then select **Connect (6)**:

   - **Server name (1)**: Enter the fully qualified domain name of the SQL managed instance that you copied from Cloud Shell.
   - **Authentication (2)**: Select **SQL Server Authentication**.
   - **User name (3)**: Enter `contosoadmin`
   - **Password (4)**: Enter `IAE5fAijit0w^rDM`
   - **Encrypt (5)**: **Mandatory**

      ![The Connect dialog in SSMS with the SQL managed instance details entered.](media/ig26-ssms22-connect-mi.png "Connect to SQL MI")

1. In SSMS, select **New Query (1)** from the toolbar and paste the following SQL script into the new query window **(2)**.

   ```SQL
   USE [WideWorldImporters<inject key="Suffix" enableCopy="false"/>];
   GO

   ALTER DATABASE [WideWorldImporters<inject key="Suffix" enableCopy="false"/>] SET ENCRYPTION ON;
   ```

   > **Note:** You turn transparent data encryption on and off on the database level. For a database in Azure SQL Managed Instance, use T-SQL.

      ![New Query and the script that turns on encryption in SSMS.](media/ig26-sec1-t2-tde.png "Turn on encryption")

1. Select **Execute (1)** from the SSMS toolbar. After a few seconds, you see the message **Commands completed successfully (2)**.

   ![Execute and the message Commands completed successfully in SSMS.](media/ig26-sec1-t2-tde-done.png "Encryption turned on")

1. You can verify the encryption state and view information on the associated encryption keys by using the [sys.dm_database_encryption_keys view](https://learn.microsoft.com/sql/relational-databases/system-dynamic-management-views/sys-dm-database-encryption-keys-transact-sql). Select **New Query (1)** on the SSMS toolbar again, and paste the following query into the new query window **(2)**:

   ```SQL
   SELECT * FROM sys.dm_database_encryption_keys
   ```

   ![The query above is pasted into a new query window in SSMS.](media/ssms-sql-mi-database-encryption-keys.png "New query")

1. Select **Execute** from the SSMS toolbar. The Results pane shows one row for each encrypted database on the instance, including **tempdb**. An **encryption_state** of **3** means that the database is encrypted. Because the instance is shared, you can see more rows than in the image.

   ![The Execute button on the SSMS toolbar is highlighted, and in the Results pane the rows about the encryption state and keys are highlighted.](media/ssms-sql-mi-database-encryption-keys-results.png "Results")

   > **Note:** By default, service-managed transparent data encryption is used. A transparent data encryption certificate is automatically generated for the server that contains the database.

1. Return to the Azure portal on the **JumpBox** VM.

1. Search and select the **WideWorldImporters<inject key="Suffix" enableCopy="false"/>** managed database that you used earlier.

   ![](media/1.png)

1. From the left navigation select **Microsoft Defender for Cloud**. Select **View database vulnerability summary**.

   ![](media/sqlmi3.png)

1. On the toolbar, select **Scan** to start a new assessment of the database.

   ![The Vulnerability assessment scan button is selected in the toolbar.](media/scan.png "Scan")

1. When the scan completes, select the **Findings** tab, enter **VA1219** into the search filter box, and observe that the previous failure is no longer in the findings list. If **VA1219** is still listed, refresh the browser, because the page can keep showing the earlier results.

   ![The Findings tab is highlighted, and VA1219 is entered into the search filter. The list displays no results.](media/sql-mi-vulnerability-assessment-failed-filter-va1219-1.png "Scan Findings List")

1. Now, select the **Passed** tab, and observe the **VA1219** check is listed with a status of **Healthy**.

   ![The Passed tab is highlighted, and VA1219 is entered into the search filter. VA1219 with a status of Healthy is highlighted in the results.](media/sql-mi-vulnerability-assessment-passed-va1219-1.png "Passed")

   >**Note:** Using the SQL Vulnerability Assessment, it is simple to identify and remediate potential database vulnerabilities, allowing you to improve your database security proactively.

>**Congratulations** on completing the Task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you have successfully validated the lab. If you are asked for **SQLDatabaseName**, enter **WideWorldImporters<inject key="Suffix" enableCopy="false"/>**.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com.

   <validation step="362d6b88-28af-412e-86ef-5b42ee3f92ff" />

## Summary
By completing this lab, you have successfully enhanced the security posture of your SQL Managed Instance by classifying sensitive data and identifying/remediating potential vulnerabilities. These steps are crucial for protecting data and ensuring compliance with regulations like GDPR

### You have successfully completed the exercise. Now click on **Next >>** from the lower right corner to move on to the next exercise.

![](./media/next2.png)
