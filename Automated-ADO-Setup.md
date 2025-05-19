# **Deploying the ALM template to a new project**

- Create blank repo in the new ADO Project
- Ensure the Power Platform Build Tools are installed in the target Azure DevOps Organisation: [https://marketplace.visualstudio.com/items?itemName=microsoft-IsvExpTools.PowerPlatform-BuildTools](https://marketplace.visualstudio.com/items?itemName=microsoft-IsvExpTools.PowerPlatform-BuildTools "https://marketplace.visualstudio.com/items?itemname=microsoft-isvexptools.powerplatform-buildtools")
- Ensure Replace Tokens is installed in the target Azure DevOps Organisation:
[https://marketplace.visualstudio.com/items?itemName=qetza.replacetokens](https://marketplace.visualstudio.com/items?itemName=qetza.replacetokens "https://marketplace.visualstudio.com/items?itemname=qetza.replacetokens")

- Create Azure AppReg:
```
Go to [https://portal.azure.com](https://portal.azure.com "https://portal.azure.com/")
- Search for App Registration, click New Registration
- Provide the name, keep other fields with default value and click Register
- Once the App is created, go to API Permissions, click Add a Permission>Select Dynamics CRM>Add Permission >Grant Admin Consent for - <tenant>
- Go to Overview>Client credentials>New Secret. Copy the value into a notepad as this will be needed later and you won’t be able to get it once navigate away from this page.
- Come back to overview, and copy the Application (client) ID and Directory (tenant) ID in the same notepad. You will need these 3 values while creating service connection
```
- Copy & paste the contents of the following file into a new YAML Pipeline (ensuring to select "Save" at the end rather than "Save & Run"):

---
## **[automated-ADO-setup.yml](https://dev.azure.com/ceox/Ceox%20Code%20Library/_git/Ceox%20Code%20Library?path=/Deployment/Scripts/Automated-ADO-Setup.yml)**

---

- Create Service Connection to Azure Repos for using the Artifact Feed in pipelines.

- Amend Pipelines settings in **Organization** Settings, uncheck the "_Protect access to repositories in YAML pipelines_" option:
_Organization Settings -> Pipelines -> Settings -> Protect access to repositories in YAML pipelines_

- Repeat the above, but this time at the project level; Amend Pipelines settings in **Project** Settings, uncheck the "_Protect access to repositories in YAML pipelines_" option:
_Project Settings -> Pipelines -> Settings -> Protect access to repositories in YAML pipelines_

- Assign the project build service account as a Project Administrator for the new project (see [Optional Steps](https://github.com/mookmac/Extended-PP-CoE-pipeline-templates-v2/wiki/Optional-Additional-ADO-Setup-Steps) for an alternative approach):
_Project Settings -> General -> Overview -> Add Administrator -> [Project Name] Build Service -> Add_

- Grant repo permissions for the build service account:
_Project Settings -> Repos -> Repositories -> Security_

- Generate a PAT (Personal Access Token) for the SOURCE organisation (for security, set expiration to T+1 day if you grant Full Access) the token will be needed for the next step - do not navigate away from this page until you have copied the token value.

## Run the newly created Pipeline in the new project.
Provide the PAT token, Tenant Id (for tenant your target PP environments will exist in), App Reg Client ID & Client Secret for the app reg created earlier (created in the same tenant as your target PP environments will exist in). After the first 3 stages the pipeline will pause to allow you to update the Client Secret in the Library Variable Group "pp-common" if you did not provide it as an input parameter when triggering the pipeline run. Once this is sorted, click "_Review_" then "_Resume_" to continue execution.

## After setup pipeline has completed

- Update line 56 of "pipelines/release-manifests/pp-latest-managed.yml" in SOURCE-Template repo.

- **[If not provided as input parameters to the setup pipeline]** Add the Client Id and Secret to the variables in pp-common. Ensure to obscure the secret variable before saving.

# **Updating the "coe-alm-accelerator-templates" repo**

This repo is cloned from [https://github.com/microsoft/coe-alm-accelerator-templates](https://github.com/microsoft/coe-alm-accelerator-templates "https://github.com/microsoft/coe-alm-accelerator-templates"). Custom behaviour is added via the Hooks templates ([https://github.com/microsoft/coe-alm-accelerator-templates/tree/main/Pipelines/Templates/Hooks](https://github.com/microsoft/coe-alm-accelerator-templates/tree/main/Pipelines/Templates/Hooks "https://github.com/microsoft/coe-alm-accelerator-templates/tree/main/pipelines/templates/hooks")). The automated-ADO-setup.yml pipeline brings the latest code from the public repo and then also takes the CXM customisations from the SOURCE repo and places them in automatically.

# **FAQs**
**Q:** _PP - Create PP Environment_ is failing with an authentication error

**A:** The Service Connection called "Power Platform Environment Manager" is created automatically in the project, it uses the ClientId and Client Secret values from the Variable Library "pp-common". If the secret has expired you can either update the Service Connection or delete it and then recreate using the original setup pipeline.

**Q:** _PP - Create PP Environment_ is failing on get root business unit task

**A:** If the requested domain is not available then the create task will try to use the displayname as the domain (this behaviour appears to be undocumented), if this fails the environment will be created with a default domain. The following pipeline tasks assume the new environment is created with the requested domain name and as such will fail if it is not.