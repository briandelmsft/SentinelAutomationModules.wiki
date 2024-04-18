# Modules

Automation Modules make it easier to perform routine triage tasks by using a preconfigured modules to retrieve and present data from your environment.

## Available Modules

* [Base Module](#Base-Module)
* [Azure Active Directory Risks](#Entra-ID-Risks)
* [File Insights](#File-Insights)
* Kusto Query Language (KQL)
* Microsoft Defender for Cloud Apps (MCAS)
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
|HighestRiskLevel|Returns the highest risk level found in Azure AD for all entities(returns unknown if no Account entities were found)|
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

The File Insights module will check if the entities are found as email attachments and will run the FileProfile() function on the provided hashes.

#### Suported Entity Types
* File
* FileHash

#### Module Parameters

|Parameter|Expected Values|Description|
|---|---|---|
|AddIncidentComments|True/False (Default:True)|When set to true, the results of the query will be added to the Sentinel Incident Comments|
|Base Module Body|Body (dynamic content)|The Body should be selected from the Dynamic content of the Base-Module response|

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
### Kusto Query Language (KQL)

The KQL module allows you to run custom KQL queries against Microsoft Sentinel or Microsoft 365 Security Advanced Hunting using the entity data from the Microsoft Sentinel incident.

### Microsoft Defender for Cloud Apps (MCAS)

The Microsoft Defender for Cloud Apps module will get the MCAS Investigation Score of the account entities of the incidient.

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