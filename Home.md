# Automated Sentinel Content Deployment

This repo uses a modified version of Microsoft's deployment process, to provide automated deployment of [ASIM parsers](https://learn.microsoft.com/en-us/azure/sentinel/normalization-parsers-overview).

Microsoft's documentation provides information for:
* [Connecting a Sentinel instance to a repo](https://learn.microsoft.com/en-us/azure/sentinel/ci-cd?tabs=github)
* [Customizing the deployment process and content parameters](https://learn.microsoft.com/en-us/azure/sentinel/ci-cd-custom-deploy?tabs=github)

## Modification

The original script:
1. Enumerates all template files within the repo.
2. Compares file hashes in Github against previous deployments to detect new content.
3. Deploys new content to Sentinel utilising powershell's [`New-AzResourceGroupDeployment`](https://learn.microsoft.com/en-us/powershell/module/az.resources/new-azresourcegroupdeployment?view=azps-11.5.0) cmdlet.
4. Stores hashes of successfully deployed templates in a csv in a separate branch.

This capability has been expanded from Microsoft's script to:
1. Register Microsoft's [Sentinel Repo][Sentinel Repo] as a [submodule](https://git-scm.com/docs/gitsubmodules).
2. Configure git to allow pattern-based sparse checkouts.
3. Checkout content for the submodule, limited to objects matching `/Parsers/ASim*`.
4. Retrieve content hashes from Microsoft's [Sentinel Repo][Sentinel Repo] in github for comparison.
5. Define specific mandatory parameter values required by the [Sentinel Repo][Sentinel Repo] content.


Templates provided in the [Sentinel Repo][Sentinel Repo] have a different structure to those exported by Sentinel itself, requiring additional permissions to deploy.
Each linked Sentinel instance creates a workflow file, the name attribute inside the workflow's yaml file provides GUID to Sentinel instance mapping.
The identity Azure Sentinel Content Deployment App (GUID) needs to be granted Log Analytics Contributor rights.
    <img src="img/log-analytics-perms.png"  width="1000" title="sentinel app perms" alt="sentinel app perms">



## Usage

### Local Content 

The easiest methods to create content to store in this repo are:
* Exporting rules from the GUI

    <img src="img/sentinel-export.png"  width="1000" title="sentinel export" alt="export analytics rule">  

<br>

* Exporting workbooks from the GUI:
    1. Select and open an existing workbook:

    <img src="img/open-workbook.png"  width="1000" title="open-workbook" alt="open workbook">  
    <br/><br/>

    2. Edit workbook definition:
    <br>

    <img src="img/edit-workbook.png"  width="500" title="edit-workbook" alt="edit workbook">  
    <br/><br/>
    
    3. Access code definition:
    <br>

    <img src="img/edit-code.png"  width="500" title="edit-code" alt="edit code">  
    <br/><br/>

    4. Download code as ARM template:
    <br>

    <img src="img/arm-download.png"  width="500" title="ARM-download" alt="download ARM template">  
    <br/><br/>
* Conversion of community YAML content

    Content can be created from detection rules stored in the [Sentinel Repo][Sentinel Repo].
    These rules are provided as YAML, but can be converted into ARM templates via powershell scripts stored within our repo.

    1. Load powershell functions for conversion.  
        `. .\ConvertAnalyticsRuleFromYamlToArm.ps1`
    2. Convert yaml content.  
        `ConvertAnalyticsRuleFromYamlToArm -inputFilePath <yaml filename> -outputFilePath <json filename>`


### SubRepo

The ASIM submodule is checked out at a specific commit, to pull in changes from the [Sentinel Repo][Sentinel Repo] issue:  
`git submodule update --remote`

## Implementation

### Per-Sentinel 

Linking a new Sentinel instance to github automatically creates a workflow for publishing content and creates an identity within Entra for use by the workflow.
[](https://learn.microsoft.com/en-us/azure/sentinel/ci-cd?tabs=github)

The powershell script deployed for this workflow should be replaced with NGS' updated version (the central copy is in the root of the repo 'sentinel-publish.ps1').
This can be achieved automatically via another automation workflow.

### Script Autoreplacement

The workflow 'ReplaceScript.yml' will automatically validate whether all workflow powershell scripts have been replaced with NGS' version.
To commit changes to files belonging to workflows, more permissions are required; these are granted via a ["Fine-Grained Personal Access Token"](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token).

The permissions granted should be scoped only to this repo, and requires the following:
|Scope|Permission|Value|
|:---|:----:|:---:|
|Account|None|N/A|
|Repo|Actions|Read-Write|
|Repo|Contents|Read-Write|
|Repo|Workflows|Read-Write|
|Repo|Metadata|Read-Only|

Once the token is created, copy its value and store that in the [repo actions secret](https://github.com/BedeGaming/sentinel-config/settings/secrets/actions) "SYNC_SCRIPT_PAT"  
<strong>n.b. The lifetime of this token is specified during its creation.  An expired token must be replaced, or this workflow will fail.</strong>


[Sentinel Repo]: https://github.com/Azure/Azure-Sentinel
