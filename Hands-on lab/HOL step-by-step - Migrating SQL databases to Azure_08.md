## Exercise 4: Integrate App Service with the virtual network

Duration: 15 minutes

In this exercise, you connect the WWI App Service to the virtual network of the SQL managed instance. You use **regional virtual network integration**: the app sends its outbound traffic through a dedicated subnet in the same region, and no VPN gateway is needed.

> **Note**: Older designs used gateway-required integration with a point-to-site VPN. That design relies on the SSTP protocol, which Azure VPN Gateway stops supporting on March 31, 2027. Use regional integration for new apps. To learn more, see [Integrate your app with an Azure virtual network](https://learn.microsoft.com/azure/app-service/overview-vnet-integration).

### Task 1: Configure VNet integration with App Services

In this task, you add the networking configuration to your App Service to enable communication with resources in the VNet.

1. In the Azure portal `https://portal.azure.com`, select **Resource groups** from the left-hand menu, select the **<inject key="Resource Group Name" enableCopy="false"/>** resource group and then select the **wwi-web-<inject key="Suffix" />** App Service from the list of resources.

   ![The wwi-web-UNIQUEID App Service is highlighted in the list of resource group resources.](media/datamod9.png "Resource group")

2. On the App Service blade, select **Networking** from the left-hand menu.

   ![On the App Service blade, Networking is selected in the left-hand menu.](media/web-app-network.png "App Service")

3. On the **Networking** page, select **Not configured** next to **Virtual network integration** under **Outbound traffic configuration**. Scroll down if you do not see it.

   ![The Not configured link next to Virtual network integration is highlighted.](media/web-app-network-output.png "App Service")

4. Now click on **Add virtual network integration** under **Virtual Network Integration**.

   ![Add VNet is highlighted on the VNet Configuration blade.](media/datamod10.png "App Service")

5. In the **Add virtual network integration** pane, enter the following, and then select **Connect (4)**:

   - **Subscription (1)**: Select the available subscription.
   - **Virtual Network (2)**: Select the virtual network of the SQL managed instance, **sqlmi-vnet**.
   - **Subnet (3)**: Select **vnet-sqlmi--cus**. It is listed under **Available for integration (subnets used by other plans)**. Do not select **GatewaySubnet** or **AzureBastionSubnet**.

      ![The virtual network, the subnet, and the Connect button in the Add virtual network integration pane.](media/ig26-ex4-t1-s5.png "Add virtual network integration")

      > **Note**: The subnet must be delegated to `Microsoft.Web/serverFarms` and must not contain other resources. If the pane shows a list of existing connections, select **New connection** to see these fields.

6. Your app restarts while the integration is applied. When it completes, the **Virtual Network Integration** page shows the virtual network and the subnet name.

   ![The virtual network name and the subnet name on the Virtual Network Integration page.](media/ig26-ex4-t1-s6.png "Virtual Network Integration")

   > **Note**: If the integration fails, select **Disconnect**, and then repeat steps 3 to 5.

### Task 2: Open the web application

In this task, you verify your web application now loads, and you can see the home page of the web app.

1. Select **Overview** in the left-hand menu of your App Service and select the **Default domain** link to open the website in a new browser tab.

   ![The Default domain link is highlighted on the Overview page.](media/app-service-url.png "Default domain")

2. Verify that the website and data are loaded correctly. The page should look similar to the following:

   ![Screenshot of the WideWorldImporters Operations Web App.](media/wwi-web-app.png "WideWorldImporters Web")

   > **Note**: It can often take several minutes for the network configuration to be reflected in the web app. If you get an error screen, try selecting Refresh a few times in the browser window. If that does not work, try selecting **Restart** on the Azure Web App's toolbar.

3. Select **Leaderboard**. The page lists the gamers and their scores, which the app reads from your database on the managed instance.

   ![The Leaderboard page of the web app with gamers and scores.](media/ig26-ex4-t2-leaderboard.png "Leaderboard")

4. Congratulations, you successfully connected your application to the new SQL MI database.

5. Note the managed database name **WideWorldImporters<inject key="Suffix" enableCopy="false"/>** and fully qualified domain name of your SQL-managed instance, which you copied from the Azure Cloud Shell as you need this database name for the next lab.

 

   > **Important**: Please make a note of the managed database named **WideWorldImporters<inject key="Suffix" enableCopy="false"/>** and fully qualified domain name of your SQL-managed instance that was created in this lab, as you will require this specific database name for Lab 2, **Data Modernization: Implementing Data Discovery & Classification**.

**Summary**
In this exercise, you successfully integrated the WWI App Service with the virtual network (VNet) that was created earlier. This regional integration lets the App Service reach the private address of the SQL Managed Instance (SQL MI) without a VPN gateway.
