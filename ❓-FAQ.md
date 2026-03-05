# Frequently Asked Questions

### Can I use both STATv1 (logic apps based modules) and STATv2 (function based modules)?

Yes, you can run both versions of STAT in the same subscription. STATv1 will continue to work. However, STATv2 has improved performance and additional features you might want to consider. 

### How can I upgrade my existing STATv1 playbooks to use STATv2?

There is no upgrade path. The existing playbooks will continue to function, but you will need to replace the STATv1 actions by STATv2 actions or create a new playbook from scratch that uses STATv2. 

### Where can I find my Microsoft Defender for Cloud Apps URL?

During the deployment you are being asked to provide the Microsoft Defender for Cloud Apps URL (formally known as MCAS). You can find this URL from the Defender portal (https://security.microsoft.com) in the Settings section.

<img width="227" alt="image" src="https://github.com/briandelmsft/SentinelAutomationModules/assets/22434561/df8473ba-a6f5-4d07-becb-01285a190abb">

Select Cloud apps and you will see the API URL in the About section.

<img width="360" alt="image" src="https://github.com/briandelmsft/SentinelAutomationModules/assets/22434561/82d1a714-8d79-4d6e-99db-fb640107b7db">

### I do not use Microsoft Defender for Cloud Apps, can I skip the URL during the installation?

You can enter a bogus string in the wizard to validate the deployment. Note that you will then not be able to call the Microsoft Defender for Cloud Apps module. 

### The Logic App designer wants the function code to use STATv2, how can I get this code?

When your Sentinel playbook is saved in a different resource group than your STATv2 deployment, the Logic App designer will prompt you for a function code before customizing your step:

<img width="303" alt="image" src="https://github.com/briandelmsft/SentinelAutomationModules/assets/22434561/347fef1c-fb65-465b-8fbd-cbe106ffd159">

You can enter the name you want (it will be use to identify the connection of the connectors in the logic app code and saved as an API connection in your current resource group). For the code, you can find it in the STATv2 function resource under **Overview** > **Functions** tab > **modules** > :

<img width="485" alt="image" src="https://github.com/briandelmsft/SentinelAutomationModules/assets/22434561/d2c18b6a-14c0-40fe-b50f-03188ef89aed">


<img width="482" alt="image" src="https://github.com/briandelmsft/SentinelAutomationModules/assets/22434561/8748114d-7686-4de8-bdee-036720b3b5fa">

You can copy the value of the key directly into your clipboard and then paste it in the **Function code** field of the connector. Note that once you have done that one time in your designer, you will no longer be prompted for future STATv2 calls for all playbooks located in the same resource group. 

### Does STAT work in GCC, GCC-H or DoD environments?

> [!IMPORTANT]
> STAT has only been tested and verified to work in Commercial and GCC-M environments.  It has been reported to function normally in GCC-H but functionality in DoD is unknown.  The Exposure modules will not work in GCC or DoD due to lack of [exposure management](https://learn.microsoft.com/security-exposure-management/microsoft-security-exposure-management).

When using STAT in another cloud verify you are using the correct endpoints in the environment variables of the STAT function app.  At this time STAT will not deploy in DoD due to the lack of availability of the Azure functions consumption plan for Linux.

#### Commercial
| Environment Variable | Value |
|---|---|
|ARM_ENDPOINT|management.azure.com|
|GRAPH_ENDPOINT|graph.microsoft.com|
|LOGANALYTICS_ENDPOINT|api.loganalytics.io|
|MDE_ENDPOINT|api.securitycenter.microsoft.com|
|M365_ENDPOINT|api.security.microsoft.com|

#### GCC
| Environment Variable | Value |
|---|---|
|ARM_ENDPOINT|management.azure.com|
|GRAPH_ENDPOINT|graph.microsoft.com|
|LOGANALYTICS_ENDPOINT|api.loganalytics.io|
|MDE_ENDPOINT|api-gcc.securitycenter.microsoft.us|
|M365_ENDPOINT|api-gcc.security.microsoft.us|

#### GCC-H
| Environment Variable | Value |
|---|---|
|ARM_ENDPOINT|management.usgovcloudapi.net|
|GRAPH_ENDPOINT|graph.microsoft.us|
|LOGANALYTICS_ENDPOINT|api.loganalytics.us|
|MDE_ENDPOINT|api-gov.securitycenter.microsoft.us|
|M365_ENDPOINT|api-gov.security.microsoft.us|
|AZURE_AUTHORITY_HOST|https://login.microsoftonline.us|

#### DoD
| Environment Variable | Value |
|---|---|
|ARM_ENDPOINT|management.usgovcloudapi.net|
|GRAPH_ENDPOINT|dod-graph.microsoft.us|
|LOGANALYTICS_ENDPOINT|api.loganalytics.us|
|MDE_ENDPOINT|api-gov.securitycenter.microsoft.us|
|M365_ENDPOINT|api-gov.security.microsoft.us|
|AZURE_AUTHORITY_HOST|https://login.microsoftonline.us|