# Exercise 2: Enable Dynamic Data Masking

### Estimated Duration: 25 minutes

In this exercise, you enable [Dynamic Data Masking](https://learn.microsoft.com/azure/azure-sql/database/dynamic-data-masking-overview) (DDM) on credit card numbers in the `WideWorldImporters` database. DDM limits sensitive data exposure by masking it to non-privileged users. This feature helps prevent unauthorized access to sensitive data by enabling customers to designate how much of the sensitive data to reveal with minimal impact on the application layer. It is a policy-based security feature that hides the sensitive data in the result set of a query over designated database fields while the data in the database is not changed.

For example, a call center's service representative may identify callers by several digits of their credit card number. However, the full credit card number should not be fully exposed to the service representative. A masking rule can be defined that obfuscates all but the last four digits of any credit card number in any query result. As another example, an appropriate data mask can be created to protect personally identifiable information (PII) data so that a developer can query production environments for troubleshooting purposes without violating compliance regulations.

## Task 1: Enable DDM on credit card numbers

When inspecting the data in the `WideWorldImporters` database using Data Discovery & Classification, you set the Sensitivity label for credit card numbers to Highly Confidential. In this task, you take another step to protect this information by enabling DDM on the `CardNumber` field in the `CreditCard` table. DDM prevents queries against that table from returning the full credit card number.

1. On the **JumpBox** VM, return to the SQL Server Management Studio (SSMS) window you opened previously.

1. Expand **Databases (1)**, expand the database **WideWorldImporters<inject key="Suffix" enableCopy="false"/> (2)** that you used in the previous exercise. Expand **Tables (3)** under the database and locate the `Sales.CreditCard` table. 

   ![](media/gt-sql-l2-25.png)

1. Expand the table columns and observe that there is a column named `CardNumber`. Right-click the table, and choose **Select Top 1000 Rows** from the context menu.

   ![The Select Top 1000 Rows item is highlighted in the context menu for the Sales.CreditCard table.](media/ssms-sql-mi-credit-card-table-select.png "Select Top 1000 Rows")

1. In the query window that opens review the Results, including the `CardNumber` field. Notice it is displayed in plain text, making the data available to anyone with access to query the database.

   ![Plain text credit card numbers are highlighted in the query results.](media/ssms-sql-mi-credit-card-table-select-results.png "Results")

1. To be able to test the mask being applied to the `CardNumber` field, you first create a user in the database to use for testing the masked field. In SSMS, In the same **Query** window replace the script with the following script:

   ```SQL
   CREATE USER DDMUser WITHOUT LOGIN;
   GRANT SELECT ON [Sales].[CreditCard] TO DDMUser;
   ```

      > **Note:** The SQL script above creates a new user in the database named `DDMUser` and grants that user `SELECT` rights on the `Sales.CreditCard` table.

1. Select **Execute** from the SSMS toolbar to run the query. You will get a message that the **commands completed successfully** in the Messages pane.

      ![](media/3.png)

1. With the new user created, run a quick query to observe the results. In the same **Query** window replace the script with the following script:

   ```SQL
   EXECUTE AS USER = 'DDMUser';
   SELECT TOP 10 * FROM [Sales].[CreditCard];
   REVERT;
   ```

1. Select **Execute** from the toolbar and examine the Results pane. Notice the credit card number, as above, is visible in plain text.

      ![The credit card number is unmasked in the query results.](media/ssms-sql-mi-ddm-results-unmasked.png "Query results")

1. You now apply DDM on the `CardNumber` field to prevent it from being viewed in query results. In the same **Query** window replace the script with the following script to apply a mask to the `CardNumber` field and then select **Execute**.

   ```SQL
   ALTER TABLE [Sales].[CreditCard]
   ALTER COLUMN [CardNumber] ADD MASKED WITH (FUNCTION = 'partial(0,"xxx-xxx-xxx-",4)');
   ```

1. Run the `SELECT` in the same **Query** window again replace the query with the below query, and observe the results. Specifically, inspect the output in the `CardNumber` field. For reference, the query is below.

   ```SQL
   EXECUTE AS USER = 'DDMUser';
   SELECT TOP 10 * FROM [Sales].[CreditCard];
   REVERT;
   ```

   ![The credit card number is masked in the query results.](media/ssms-sql-mi-ddm-results-masked.png "Query results")

   >**Note:** The `CardNumber` is now displayed using the mask applied to it, so only the card number's last four digits are visible. Dynamic Data Masking is a powerful feature that enables you to prevent unauthorized users from viewing sensitive or restricted information. It's a policy-based security feature that hides the sensitive data in the result set of a query over designated database fields while the data in the database is not changed.

## Task 2: Apply DDM to email addresses

From the findings of the Data Discovery & Classification report, you saw that email addresses are labeled Confidential. In this task, you use one of the built-in functions for masking email addresses using DDM to help protect this information.

1. For this, you target the `LoginEmail` field in the `[dbo].[Gamer]` table. In the same **Query** window replace the script with the following script and select **Execute** the following script:

   ```SQL
   SELECT TOP 10 * FROM [dbo].[Gamer]
   ```

   ![In the query results, full email addresses are visible.](media/ddm-select-gamer-results.png "Query results")

1. Now, as you did above, grant the `DDMUser` `SELECT` rights on the [dbo].[Gamer]. In the same **Query** window replace the script with the following script, and then select **Execute**:

   ```SQL
   GRANT SELECT ON [dbo].[Gamer] to DDMUser;
   ```

1. Next, apply DDM on the `LoginEmail` field to prevent it from being viewed in full in query results. In the same **Query** window replace the script with the following script to apply a mask to the `LoginEmail` field, and then select **Execute**.

   ```SQL
   ALTER TABLE [dbo].[Gamer]
   ALTER COLUMN [LoginEmail] ADD MASKED WITH (FUNCTION = 'email()');
   ```

   > **Note**: Observe the use of the built-in `email()` masking function above. This masking function is one of several pre-defined masks available in SQL Server databases.

1. Run the `SELECT` query below, and observe the results. Specifically, inspect the output in the `LoginEmail` field. For reference, the query is below.

   ```SQL
   EXECUTE AS USER = 'DDMUser';
   SELECT TOP 10 * FROM [dbo].[Gamer];
   REVERT;
   ```

   ![The email addresses are masked in the query results.](media/ddm-select-gamer-results-masked.png "Query results")

>**Congratulations** on completing the Task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you have successfully validated the lab. 
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com.

   <validation step="506c984d-5214-4405-949b-a7954abb1e21" />

## Task 3: Mask part of a date and unmask a single column

The classification report also flagged the **NationalIDNumber** and **BirthDate** columns of the `HumanResources.Employee` table as **Confidential - GDPR**. In this task, you mask both columns, and then let one user see the real value of only one of them. The `datetime()` mask hides just one part of a date, and granular `UNMASK` permissions apply to a schema, a table or a single column.

1. In the same **Query** window replace the script with the following script, and then select **Execute**. It grants `DDMUser` access to the table and shows the original values.

   ```SQL
   GRANT SELECT ON [HumanResources].[Employee] TO DDMUser;

   SELECT TOP 10 BusinessEntityID, JobTitle, BirthDate, NationalIDNumber
   FROM [HumanResources].[Employee]
   ORDER BY BusinessEntityID;
   ```

   ![The original BirthDate and NationalIDNumber values in the results.](media/ig26-sec2-t3-s1.png "Original values")

1. Replace the script with the following script, and then select **Execute**. It masks the year of the birth date and the whole national ID number.

   ```SQL
   ALTER TABLE [HumanResources].[Employee]
   ALTER COLUMN [BirthDate] ADD MASKED WITH (FUNCTION = 'datetime("Y")');

   ALTER TABLE [HumanResources].[Employee]
   ALTER COLUMN [NationalIDNumber] ADD MASKED WITH (FUNCTION = 'default()');
   ```

1. Replace the script with the following script, and then select **Execute**. Compare the results with step 1: the year of **BirthDate** is masked and always shows `2000`, the month and day stay visible, and **NationalIDNumber** shows `xxxx`.

   ```SQL
   EXECUTE AS USER = 'DDMUser';
   SELECT TOP 10 BusinessEntityID, JobTitle, BirthDate, NationalIDNumber
   FROM [HumanResources].[Employee]
   ORDER BY BusinessEntityID;
   REVERT;
   ```

   ![Both columns are masked in the results for DDMUser.](media/ig26-sec2-t3-s3.png "Masked values")

1. Replace the script with the following script, and then select **Execute**. It lets `DDMUser` see the real values of the **BirthDate** column only.

   ```SQL
   GRANT UNMASK ON [HumanResources].[Employee]([BirthDate]) TO DDMUser;

   EXECUTE AS USER = 'DDMUser';
   SELECT TOP 10 BusinessEntityID, JobTitle, BirthDate, NationalIDNumber
   FROM [HumanResources].[Employee]
   ORDER BY BusinessEntityID;
   REVERT;
   ```

1. Check the results. **BirthDate** shows the real values again, and **NationalIDNumber** is still masked.

   ![BirthDate shows real values and NationalIDNumber is still masked.](media/ig26-sec2-t3-s5.png "One column unmasked")

1. Replace the script with the following script, and then select **Execute** to list every masked column in the database. The list shows the four columns that you masked in this exercise.

   ```SQL
   SELECT tbl.name AS table_name, c.name AS column_name, c.masking_function
   FROM sys.masked_columns AS c
   JOIN sys.tables AS tbl ON c.[object_id] = tbl.[object_id]
   WHERE c.is_masked = 1;
   ```

   ![The four masked columns and their masking functions.](media/ig26-sec2-t3-s6.png "Masked columns")

   > **Note**: Masking limits accidental exposure. It does not stop a user who can run their own queries from guessing values, so combine it with permissions and auditing.

## Summary
You applied Dynamic Data Masking to the **CardNumber** field in the **Sales.CreditCard** table, the **LoginEmail** field in the **dbo.Gamer** table, and the **BirthDate** and **NationalIDNumber** fields in the **HumanResources.Employee** table. You also gave one user permission to see a single masked column. Sensitive information is no longer fully exposed to non-privileged users, which improves the security posture of the WideWorldImporters database.

## You have successfully completed the lab.
