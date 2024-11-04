# Frequently Asked Questions

### Can I use both STATv1 (logic apps based modules) and STATv2 (function based modules)?

Yes, you can run both versions of STAT in the same subscription. STATv1 will continue to work. However, STATv2 has improved performance and additional features you might want to consider. 

### How can I upgrade my existing STATv1 playbooks to use STATv2?

There is no upgrade path. The existing playbooks will continue to function, but you will need to replace the STATv1 actions by STATv2 actions or create a new playbook from scratch that uses STATv2. 

### Why cannot I see the STAT custom connector in the logic app designer?

The connector is only visible for logic apps created in the same region as the connector.

### Why is the Defender for Cloud Apps module failing?

Microsoft has announced the retirement of the investigation priority score which this module is based on.  The retirement was announced in Message Center MC889532.  As this module is based on this score, it's absence will cause the module to fail with an error such as:

```json
{
    "Error": "Module processing failed, an unknown exception has occurred.",
    "InvocationId": "170d5892-08cd-4c18-9e2b-5aaf263fa877",
    "Traceback": [
        "Traceback (most recent call last):\n",
        "  File \"/home/site/wwwroot/modules/__init__.py\", line 19, in main\n    return_data = coordinator.initiate_module(module_name=module_name, req_body=req_body)\n",
        "  File \"/home/site/wwwroot/shared/coordinator.py\", line 21, in initiate_module\n    return_data = mdca.execute_mdca_module(req_body)\n",
        "  File \"/home/site/wwwroot/modules/mdca.py\", line 50, in execute_mdca_module\n    current_account['ThreatScore'] = 0 if mdcaresults['threatScore'] is None else mdcaresults['threatScore']\n",
        "KeyError: 'threatScore'\n"
    ]
}
```

Subsequent releases of STAT will address this failure, likely by retiring the module.  This work is being tracked under https://github.com/briandelmsft/STAT-Function/issues/106.

In the interim it is recommended to stop use of this module, including removing it from the risk scoring calculation.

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
> STAT has only been tested and verified to work in Commercial and GCC environments

To use STAT in another cloud verify you are using the correct endpoints in the environment variables of the STAT function app.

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
|AZURE_AUTHORITY_HOST|login.microsoftonline.us|

#### DoD
| Environment Variable | Value |
|---|---|
|ARM_ENDPOINT|management.usgovcloudapi.net|
|GRAPH_ENDPOINT|dod-graph.microsoft.us|
|LOGANALYTICS_ENDPOINT|api.loganalytics.us|
|MDE_ENDPOINT|api-gov.securitycenter.microsoft.us|
|M365_ENDPOINT|api-gov.security.microsoft.us|
|AZURE_AUTHORITY_HOST|login.microsoftonline.us|