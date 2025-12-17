# Updating STATv2

> [!NOTE]
> These upgrade instructions only apply to existing deployments of STAT v2, including pre-release versions (>= 1.5). For versions prior to v1.5 refer to [migration](Migration)

In most cases, only a single step is required to update to a new version of STATv2, but in some cases more steps may be required.  The steps required depend on the version you are upgrading from and to.

This table indicates at which versions specific upgrade steps are required. If you are upgrading multiple versions, ensure you look at all intermediate versions to see if additional steps are required.  For example, upgrading from v2.0.1 to v2.0.14 only requires the function app to be upgraded.  However, upgrading from v1.5.0 to v2.0.14 requires the function app upgrade, permissions script and connector upgrade.

[
![GitHub Release](https://img.shields.io/github/v/release/briandelmsft/STAT-Function?label=latest%20release)
![GitHub Release](https://img.shields.io/github/v/release/briandelmsft/STAT-Function?include_prereleases&label=latest%20release%20(including%20previews))
](https://github.com/briandelmsft/STAT-Function/releases)


|Upgrading to Release|[Upgrade Function App](#upgrading-the-function-app)|[Upgrade Connector](#Upgrading-the-connector)|[Add Permissions](#adding-permissions)|[Python Version](#upgrade-python)|
|---|:--:|:---:|:---:|---:|
|v2.0.0|✅️|✅️|✅️|3.10|
|v2.0.1|✅️|❌|❌|3.10|
|v2.0.2|✅️|❌|❌|3.10|
|v2.0.8|✅️|❌|❌|3.10|
|v2.0.14|✅️|❌|❌|3.10|
|v2.0.16|✅️|❌|❌|3.10|
|v2.0.21|✅️|☑️|❌|3.10|
|v2.1.0|✅️|☑️|☑️|3.10|
|v2.2.0|✅️|☑️|❌|3.10|
|v2.3.0|✅️|❌|☑️|✅️ 3.12|

> ✅️ This step must be performed to upgrade to this version  
☑️ This step is optional and only needed for new functionality  
❌ This step is not required to upgrade to this version


## Upgrading the function app

1. Navigate to the function app within the Azure Portal
2. Select Settings -> Environment variables
3. Click on `WEBSITE_RUN_FROM_PACKAGE`
4. Change the value to the new build, presently this is `https://github.com/briandelmsft/STAT-Function/releases/download/v2.3.0/stat.zip`
5. Click Apply
6. Click Apply
7. Click Confirm
8. Click Overview
9. Click Restart

## Upgrading the connector

To upgrade the connector, you need to first collection information about your existing STATv2 Deployment.

1. In the Azure Portal navigate to `Logic Apps Custom Connector` and locate the connector for STATv2
2. Make note of the Azure region and Resource Group the STATv2 connector is deployed to
3. On the Overview page click on `JSON View`
4. Make note of the `name` and `displayName` values for the connector (ignore the displayName under connectionParameters)
5. In the Azure Portal navigate to `Function App` and locate the STATv2 function app
6. On the Overview page click on `JSON View`
7. Make note of the `name`, `id` and `hostNames`
8. Deploy the template below supplying the following information:

|Field|Value|Sample|
|---|---|---|
|Custom Connector Name|`name` from Step 3|SentinelTriageAssistantv2|
|Custom Connector Display Name|`displayName` from Step 3|STAT v2|
|STAT Function Site Name|`hostNames` from Step 6|stat-&lt;randomvalue&gt;.azurewebsites.net|
|STAT Function Name|`name` from Step 6|stat-&lt;randomvalue&gt;|
|STAT Function Resource Id|`id` from Step 6|/subscriptions/&lt;subId&gt;/resourceGro...|
|Deploy Basic Sample|false|false|
|Basic Sample Template|none|none|
|Basic Sample Playbook Name|none|none|

> [!NOTE]
> `Basic Sample Template` and `Basic Sample Playbook Name` are required fields, you will need to supply a value such as `none`.  These fields are ignored when the Sample is not being deployed. Additionally, there is no need to redeploy the sample during a connector upgrade.

### Deploy Connector Upgrade

When deploying the updated connector, select the same region and resource group where the existing connector is located to update it.  Selecting a different region or resource group will result in a second connector being deployed.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fbriandelmsft%2FSentinelAutomationModules%2Fmain%2FConnector%2Fconnector.json)


## Adding Permissions

Follow the Grant Permissions steps in the [deployment documentation](Deployment#grant-permissions) to update the permissions.

## Upgrade Python

It is critical to run the appropriate version of Python for the build you have deployed.  To check/change your Python version

1. Navigate to the function app within the Azure Portal
2. Select Settings -> Configuration -> Stack Settings
3. Set the appropriate version
4. Click Apply
5. Restart the function app

## Release notes

Release highlights for larger releases can be found in our [Discussions](https://github.com/briandelmsft/SentinelAutomationModules/discussions/categories/announcements) and more detailed release notes for each version of STATv2 can be found [here](https://github.com/briandelmsft/STAT-Function/releases)