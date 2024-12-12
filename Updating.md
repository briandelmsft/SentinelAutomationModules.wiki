# Updating STATv2

> [!NOTE]
> These upgrade instructions only apply to existing deployments of STAT v2, including pre-release versions (>= 1.5). For versions prior to v1.5 refer to [migration](Migration)

In most cases, only a single step is required to update to a new version of STATv2, but in some cases more steps may be required.  The steps required depend on the version you are upgrading from and to.

This table indicates at which versions specific upgrade steps are required. If you are upgrading multiple versions, ensure you look at all intermediate versions to see if additional steps are required.  For example, upgrading from v2.0.1 to v2.0.14 only requires the function app to be upgraded.  However, upgrading from v1.5.0 to v2.0.14 requires both the function app upgrade and permissions to be added.

[
![GitHub Release](https://img.shields.io/github/v/release/briandelmsft/STAT-Function?label=latest%20release)
![GitHub Release](https://img.shields.io/github/v/release/briandelmsft/STAT-Function?include_prereleases&label=latest%20release%20(including%20previews))
](https://github.com/briandelmsft/STAT-Function/releases)


|Upgrading to Release|Upgrade Function App|Upgrade Connector|Add Permissions|
|---|:--:|:---:|:---:|
|v1.5.0|✅️|✅️|✅️|
|v2.0.0|✅️|❌|✅️|
|v2.0.1|✅️|❌|❌|
|v2.0.2|✅️|❌|❌|
|v2.0.8|✅️|❌|❌|
|v2.0.14|✅️|❌|❌|
|v2.0.16|✅️|❌|❌|

> ✅️ This step must be performed to upgrade to this version  
❌ This step is not required to upgrade to this version

## Upgrading the function app

1. Navigate to the function app within the Azure Portal
2. Select Settings -> Environment variables
3. Click on `WEBSITE_RUN_FROM_PACKAGE`
4. Change the value to the new build, presently this is `https://github.com/briandelmsft/STAT-Function/releases/download/v2.0.16/stat.zip`
5. Click Apply
6. Click Apply
7. Click Confirm
8. Click Overview
9. Click Restart

## Upgrading the connector

At this time, no version upgrades require a connector upgrade.  These upgrade steps will be documented at a future time when required.

## Adding Permissions

Follow the Grant Permissions steps in the [deployment documentation](Deployment#grant-permissions) to update the permissions.

## Release notes

Release notes for each version of STATv2 can be found [here](https://github.com/briandelmsft/STAT-Function/releases)