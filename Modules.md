# Modules

Automation Modules make it easier to perform routine triage tasks by using a preconfigured modules to retrieve and present data from your environment.

## Available Modules

* [Base Module](#Base-Module)
* [Entra ID Risks](#Entra-ID-Risks)
* [File Insights](#File-Insights)
* [Kusto Query Language (KQL)](#Kusto-Query-Language-KQL)
* [Microsoft Defender for Cloud Apps (MCAS)](#Microsoft-Defender-for-Cloud-Apps-MCAS)
* Microsoft Defender for Endpoint
* Office 365 Out of Office
* Microsoft Sentinel Related Alerts
* Microsoft Sentinel Threat Intelligence
* Microsoft Sentinel User Entity Behavior Analytics
* Microsoft Sentinel Watchlists
* Risk Scoring
* Run Playbook
* Create Incident

### Base Module

The Base module processes incident or alert data and prepares it for consumption by other modules.  This includes enriching entity data with Entra ID lookups and IP data with Geo location information. The base module must be called before any other modules in this solution as it performs important data enrichment and normalization activities that the other modules will use.

#### Supported Entity Types
* Account
* IP
* Host
* File
* FileHash
* DnsDomain
* URL

#### Input Parameters

|Parameter|Expected Values|Description|
|---|---|---|
|AddAccountComment|True/False (Default:True)|Add comment to Sentinel incident with account enrichments|
|AddIPComment|True/False (Default:True)|Add comment to Sentinel incident with IP enrichments|
|EnrichIPsWithGeoData|True/False (Default:True)|When set to true, IP address entities will be returned with Geo enrichment data such as Country, City and LAT/LONG|
|Incident or Alert Body|Trigger Body (dynamic content)|Carries the body of the Sentinel Incident or Alert trigger data to the STAT function|
|MultiTenantConfig|For cross tenant deployments, this carries the necessary tenant information (see [MSSP](MSSP))|
|VersionCheckType|Major/Minor/Build/None (Default:Build)|Configures what type of STAT updates you will be notified about or disables all notifications|

### Entra ID Risks

The Entra ID Risks module (formally known as the Azure Active Directory Risks module) will retrieve the level of risk of the users in Azure AD Identity Protection as well as [suspicious](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings#report-suspicious-activity)/[fraudulent](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings#fraud-alert) MFA Reports and MFA Failures.

#### Suported Entity Types
* Accounts

#### Module Parameters

|Parameter|Expected Values|Description|
|---|---|---|
|AddIncidentComments|True/False (Default:True)|When set to true, the results of the query will be added to the Sentinel Incident Comments|
|AddIncidentTask|True/False (Default:False)|When set to true, a task will be added to the Sentinel incident to review the query results if results are found.|
|BaseModuleBody|Body (dynamic content)|The Body should be selected from the Dynamic content of the Base-Module response|
|IncidentTaskInstructions|Markdown Text|A list of instructions you want to include in the task|
|LookbackInDays|1-90|This defines how far back to look through the SecurityAlert tables in Sentinel|
|MFAFailureLookup|True/False (Default:True)|This enables the lookup the SigninLogs table for MFA failures|
|MFAFraudLookup|True/False (Default:True)|This enables the lookup the AuditLogs table for suspicious MFA and MFA fraud reports|


#### Return Properties

|Property|Description|
|---|---|
|AnalyzedEntities|Returns the number of entities analyzed (returns 0 if no Account entities were found)|
|HighestRiskLevel|Returns the highest risk level found in Entra ID for all entities(returns unknown if no Account entities were found)|
|FailedMFATotalCount|Returns the total failed MFA request in the SigninLogs table for all entities (returns 0 if no Account entities were found)|
|MFAFraudTotalCount|Returns the total MFA fraud reports in the AuditLogs table for all entities (returns 0 if no Account entities were found)|
|ModuleName|The internal Name of the Playbook|
|DetailedResults|An array containing the details for each entity|

#### Sample Return

```
{
  "AnalyzedEntities": 2,
  "FailedMFATotalCount": 31,
  "HighestRiskLevel": "low",
  "MFAFraudTotalCount": 1,
  "ModuleName": "AADRisksModule",
  "DetailedResults": [
    {
      "UserFailedMFACount": 0,
      "UserMFAFraudCount": 1,
      "UserId": "17de02b6-b883-4f4f-9acd-02ec09d160cd",
      "UserPrincipalName": "alice@contoso.com",
      "UserRiskLevel": "none"
    },
    {
      "UserFailedMFACount": 31,
      "UserMFAFraudCount": 0,
      "UserId": "7ec8eef7-784d-4afd-91a1-1fd433bfc3ee",
      "UserPrincipalName": "john@contoso.com",
      "UserRiskLevel": "low"
    }
  ]
}
```

### File Insights

The File Insights module will check if the entities are found as email attachments and will run the [FileProfile()](https://learn.microsoft.com/en-us/microsoft-365/security/defender/advanced-hunting-fileprofile-function?view=o365-worldwide) function on the provided hashes.

#### Supported Entity Types
* File
* FileHash

#### Module Parameters

|Parameter|Expected Values|Description|
|---|---|---|
|BaseModuleBody|Body (dynamic content)|The Body should be selected from the Dynamic content of the Base-Module response|
|AddIncidentComments|True/False (Default:True)|When set to true, the results of the query will be added to the Sentinel Incident Comments|


#### Return Properties

|Property|Description|
|---|---|
|AnalyzedEntities|Number of entities analyzed in the module|
|EntitiesAttachmentCount|Number of times the entities were found in email attachements|
|HashedInvalidSignatureCount|Number of hashes of files with no or invalid signatures found|
|HashesLinkedToThreatCount|Number of hashes of files linked with a known threat found|
|HashesNotMicrosoftSignedCount|Number of hashes of files not signed by Microsoft found|
|HashesThreatList|List of known threat for hashes parsed witht the function FileProfile()|
|MaximumGlobalPrevalence|Highest global prevalence score found in the FileProfile() output|
|MinimumGlobalPrevalence|Lowest global prevalence score found in the FileProfile() output|
|ModuleName|The internal Name of the Playbook|
|DetailedResults|An array of Files and HashFiles|

#### Sample Return

```
{
    "AnalyzedEntities": 2,
    "EntitiesAttachmentCount": 0,
    "HashedInvalidSignatureCount": 0,
    "HashesLinkedToThreatCount": 0,
    "HashesNotMicrosoftSignedCount": 0,
    "HashesThreatList": [],
    "MaximumGlobalPrevalence": 948591,
    "MinimumGlobalPrevalence": 751340,
    "ModuleName": "FileModule",
    "DetailedResults": [
    {
        "EmailAttachmentCount": 0,
        "EmailAttachmentFileSize": "",
        "EmailAttachmentFirstSeen": "",
        "EmailAttachmentLastSeen": "",
        "FileName": "",
        "GlobalFirstSeen": "2018-09-17T22:09:03.4724305Z",
        "GlobalLastSeen": "2021-11-04T13:34:41.1027033Z",
        "GlobalPrevalence": 948591,
        "IsCertificateValid": 1,
        "MD5": "7353f60b1739074eb17c5f4dddefe239",
        "Publisher": "Microsoft Corporation",
        "SHA1": "6cbce4a295c163791b60fc23d285e6d84f28ee4c",
        "SHA256": "de96a6e69944335375dc1ac238336066889d9ffc7d73628ef4fe1b1b160ab32c",
        "SignatureState": "SignedValid",
        "ThreatName": ""
    },
    {
        "EmailAttachmentCount": 0,
        "EmailAttachmentFileSize": "",
        "EmailAttachmentFirstSeen": "",
        "EmailAttachmentLastSeen": "",
        "FileName": "",
        "GlobalFirstSeen": "2018-09-18T21:23:46.1435835Z",
        "GlobalLastSeen": "2021-11-04T13:32:43.879195Z",
        "GlobalPrevalence": 751340,
        "IsCertificateValid": 1,
        "MD5": "ae61d8f04bcde8158304067913160b31",
        "Publisher": "Microsoft Corporation",
        "SHA1": "4f4970c3545972fea2bc1984d597fc810e6321e0",
        "SHA256": "25c8266d2bc1d5626dcdf72419838b397d28d44d00ac09f02ff4e421b43ec369",
        "SignatureState": "SignedValid",
        "ThreatName": ""
    }]
}
```
### Kusto Query Language \(KQL\)

This module allows you to run custom KQL queries against Microsoft Sentinel, Azure Data Explorer or Microsoft 365 Advanced Hunting.  In these queries you can filter the results based on the entities data from you Microsoft Sentinel Incident

#### Supported Entity Types
* Account
* IP Address
* Host

#### Module Parameters

|Parameter|Expected Values|Description|
|---|---|---|
|BaseModuleBody|Body (dynamic content)|The Body should be selected from the Dynamic content of the Base-Module response|
|AddIncidentComments|True/False (Default:True)|When set to true, the results of the query will be added to the Sentinel Incident Comments.  A maximum of 10 search results will be included|
|AddIncidentTask|True/False (Default:False)|When set to true, a task will be added to the Sentinel incident to review the query results if results are found.|
|IncidentTaskInstructions|Markdown Text|A list of instructions you want to include in the task|
|KQL Query|KQL Query|The KQL Query you wish to execute|
|LookbackInDays|1-90|This defines how far back to look back in the data, note this is limited to 30 days for Microsoft 365 Advanced Hunting|
|QueryDescription|Text String (optional)|This description will be added to the incident comments to provide additional context on the query|
|RunQueryAgainst|Sentinel/M365|This defines if the KQL query will run against the Microsoft Sentinel data or the M365 Defender Advanced Hunting data|

#### Building your KQL Query

In your KQL query you will have access to 3 tables built from the entity data of your Sentinel Incident.  You can use these tables through join or where clauses in your query to locate the results you are looking for.

For best results, limit your query results to as few columns of data as possible.  Including many columns may result in the ability to add comments to the incident to fail.  Also, while you query may return many records and the count will always be returned, on the the first 10 records will include detailed column data.  Consider using project and/or summarize in your query to optimize the returned results to just the data that is needed.

##### Sentinel Query Special Considerations

* Only the first 10 records will be returned in the detailed results array.  When using this array, such as when using the option to AddIncidentComments consider using the sort function so the most important records are returned in the first 10. This does not impact the ResultsCount that is returned.
* It is recommended to limit the number of column data returned to what is needed.  Consider the use of project or summarize to do this.
* If you need your query to assess multiple time ranges, for example comparing the last day of data to the last week of data, ensure to set the LookbackInDays to the larger time window and incoroporate the more granular time windows through filter in your KQL query.

##### M365 Query Special Considerations

* Only the first 10 records will be returned in the detailed results array.  When using this array, such as when using the option to AddIncidentComments consider using the sort or summarize functions so the most important records are returned in the first 10. This does not impact the ResultsCount that is returned.
* It is recommended to limit the number of column data returned to what is needed.  Consider the use of project or summarize to do this.
* When querying Microsoft 365 Security advanced hunting the LookbackInDays parameter is ignored.  To limit your query to a specific time period please include a time filter in your KQL query syntax such as:

```
DeviceLogonEvents
| where Timestamp > ago(7d)
```

##### Azure Data Explorer Special Considerations

To send a query Azure Data Explorer using this module select *Sentinel* in the *RunQueryAgainst* input.  To perform this query we use the [Azure Monitor proxy](https://learn.microsoft.com/azure/azure-monitor/logs/azure-monitor-data-explorer-proxy).

Queries to Azure Data Explorer should be formatted as:

```
adx('https://clustername.kusto.windows.net/DatabaseName').TableName
```

Additionally, you must give the Run-KQLQuery managed identity access to the Database Viewer role on all ADX databases you wish to query.  This is not done by the GrantPermissions.ps1 PowerShell script.

> More information on granting permissions in ADX can be found [here](https://learn.microsoft.com/azure/data-explorer/manage-database-permissions)

##### Incident Tasks Considerations

When adding a task to an Incident a link to the query results will be supplied in the task.  This link will always search the time window when the KQL query was executed.  However, if you include relative time filters such as ago(7d) the results will not be consistent over time as this will be evaluated at the time filter will be evaluated at the time you click the link.

If you need to embed a time range in your query, it is recommended to encode the static time range into the query.

##### The following entity tables are available to you in both Sentinel and M365 Queries

***accountEntities***

|UserPrincipalName|SamAccountName|ObjectSID|AADUserId|ManagerUPN|
|---|---|---|---|---|
|user@contoso.com|user|S-1-5-21-565368899-1117343155-2447612341-32656|f4ab0870-413b-4716-845c-426821fc9e96|manager@contoso.com|

***ipEntities***

|IPAddress|Latitude|Longitude|Country|State|
|---|---|---|---|---|
|40.82.187.199|43.64280|-79.38705|canada|ontario|

***hostEntities***

|FQDN|Hostname|
|---|---|
|computer01.contoso.com|computer01|

These tables can be used in your KQL queries in any way you like.  For example, if you wanted to check if any of the users in your Incident have failed to login to Azure AD due to a bad password more than 10 times, you could write a query like this:

```
accountEntities
| join kind=inner (SigninLogs | where ResultType == 50126 | summarize FailureCount=count() by UserPrincipalName | where FailureCount >= 10) on UserPrincipalName
```

If you would prefer to use a where statement instead of a join, the following query would produce a similar result:

```
let UPNs = accountEntities | project UserPrincipalName;
SigninLogs
| where UserPrincipalName in (UPNs) and ResultType == 50126
| summarize FailureCount=count() by UserPrincipalName
| where FailureCount >= 10
```

##### The following scalar value is available to you in Sentinel queries

***incidentArmId***

incidentArmId will contain the string value of the Incident ARM Id such as: '/subscriptions/subId/resourceGroups/rgName/providers/Microsoft.OperationalInsights/workspaces/workspacename/providers/Microsoft.SecurityInsights/Incidents/incidentId'

This can be used if you want to retrieve the current incident details in a KQL query, such as the RelatedAnalyticRuleIds, AlertIds or other incident properties

```
SecurityIncident
| where IncidentUrl endswith incidentArmId
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| project Title, Severity, Status, RelatedAnalyticRuleIds, AlertIds
```

#### Return Properties

|Property|Description|
|---|---|
|DetailedResults|An array of each record found by the KQL query|
|LogicAppRunId|Returns the Run id for that instance of the module run history to assist in troubleshooting|
|ModuleName|The internal Name of the Playbook|
|ResultsCount|Number of results found by the KQL query|
|ResultsFound|true/false indicating if results were found by the KQL query|

#### Sample Return

```
{
  "DetailedResults": [
    {
      "Result1Column1Name": "Column1Value",
      "Result1Column2Name": "Column2Value",
      "Result1Column3Name": "Column3Value",
      "Resul1tColumn4Name": "Column4Value",
      "Result1Column5Name": "Column5Value"
    },
    {
      "Result2Column1Name": "Column1Value",
      "Result2Column2Name": "Column2Value",
      "Result2Column3Name": "Column3Value",
      "Resul12Column4Name": "Column4Value",
      "Result2Column5Name": "Column5Value"
    }
  ],
  "ModuleName": "KQLModule",
  "ResultsCount": 2,
  "ResultsFound": true,
}
```


### Microsoft Defender for Cloud Apps \(MCAS\)

The Microsoft Defender for Cloud Apps (formally known as Microsoft Cloud App Security) module will get the (investigation score)[https://docs.microsoft.com/en-us/cloud-app-security/tutorial-ueba#understand-the-investigation-priority-score] of the account entities of the incident along with the history of that score and trending information. 

#### Supported Entity Types
* Account

#### Module Parameters

|Parameter|Expected Values|Description|
|---|---|---|
|BaseModuleBody|Body (dynamic content)|The Body should be selected from the Dynamic content of the Base-Module response|
|AddIncidentComments|True/False (Default:True)|When set to true, the results of the query will be added to the Sentinel Incident Comments|
|TopUserThreshold|Top user threshold (integer)|Return how many users are a part of the top X of account ordered by investigation score (X being the Top user threshold)|
|ScoreThreshold|Score (integer)|Minimum investigation score for a user|

#### Return Properties

|Property|Description|
|---|---|
|AnalysedEntities|Number of entities analyzed|
|AboveThreholdCount|Number of accounts foud above the specified threshold|
|MaximumScore|Maximum score found for all entities|
|HighestScorePercentile|Highest score percentile for all entities|
|TopUserThresholdCount|Number of accounts in the selected top number of users (defined by TopUserThreshold)|
|AnyThreatScoreTrendingUp|Return true if any accounts have a score trending up|
|ModuleName|The internal Name of the Playbook|
|DetailedResults|An array of user with their respective score|

## Sample Return

```
{
  "AboveThreholdCount": 0,
  "AnalyzedEntities": 1,
  "HighestScorePercentile": 0,
  "TopUserThresholdCount": 0,
  "AnyThreatScoreTrendingUp": false,
  "DetailedResults": [
    {
      "ThreatScore": 270,
      "IsTopThreatScore": false,
      "UserId": "312b4fab-fa2e-43d4-9885-5a78ae6772b9",
      "UserPrincipalName": "bob@xontoso.com",
      "ThreatScoreTrendingUp": false,
      "LastThreatScorePercentile": 0,
      "ThreatScoreHistory": [
        {
          "dateFormatted": "20221011",
          "dateUtc": 1665531216000,
          "score": 0,
          "percentile": 0,
          "breakdown": {}
        },
        {
          "dateFormatted": "20221010",
          "dateUtc": 1665444816000,
          "score": 0,
          "percentile": 0,
          "breakdown": {}
        }
      ]
    }
  ],
  "MaximumScore": 270,
  "ModuleName": "MCASModule"
}
```

### Microsoft Defender for Endpoint

The Microsoft Defender for Endpoint module will return the risk score and exposure level from Microsoft Defender for Endpoint of all the machines on which a user logged on interactively and for all machines with specified IP addresses.

### Office 365 Out of Office

The Out Of Office module takes user entity data and determines if the user has an Out of Office message set on their Office 365 mailbox.

### Microsoft Sentinel Related Alerts

The Related Alerts module takes the incident entity data and determines if other alerts about those same entities exist in Microsoft Sentinel within a specified timeframe.

### Microsoft Sentinel Threat Intelligence

The Threat Intelligence module takes the incident entities and allows you to cross refernce them against data in the ThreatIntelligenceIndicator table.

### Microsoft Sentinel User Entity Behavior Analytics

The UEBA module allows you to take user entity data and lookup those users in the BehaviorAnalytics table to identity activities performed by the user that deviate from their previous patterns of behavior.

### Microsoft Sentinel Watchlists

The Microsoft Sentinel Watchlists module allows you to compare entity data from an incident against a watchlist to determine if that entity is present.  This supports watchlists containing columns with UserPrincipalNames, IP Addresses, or CIDR address blocks.

### Risk Scoring

The Risk Scoring module takes the output from other STAT modules to calculate a relative risk score.  This score can then be consumed by the calling Logic app to define different outcomes based on the score returned.

### Run Playbook

The Run Playbook module can be used to invoke other Microsoft Sentinel Playbooks.  In situations where you are analyzing an incident using STAT, under certain conditions you may want to initiate other playbooks instead of incorporating the logic of those playbooks into your main STAT triage playbooks.  This module allows you to reuse other playbooks as needed during an incident triage.

### Create Incident

Allows for the creation of Sentinel incidents from a Sentinel alert where an incident does not already exist.  This is useful when triaging large volumes of low quality alerts to determine which should be elevated to an incident.