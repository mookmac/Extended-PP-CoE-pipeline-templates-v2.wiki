# 1.
**[Currently Optional (code using this is commented out in the "PP - Create PP Environment" pipeline)]** Create Azure Resource Manager Service Connection in the target ADO Organisation.

# 2.
**[Optional]** Create Artifact feed in the local organisation/project.

# 3.
**[TBC - may be redundant if Create PP Environment pipeline can do this automatically]**

Create variable library group for each target environment: "pp-env-dev", "pp-env-test", "pp-env-uat", "pp-env-prod".

# 4.
**If not assigning the Build Service user as a Project Administrator then follow these steps instead:**
- Allow "_Edit build pipeline_" and "_Queue builds_" permission for the Build Service user:
_Pipelines -> Pipelines -> [elipsis] -> Manage Security -> [Project Name] Build Service_
- Assign Creator permission to the build service in the Library:
_Pipelines -> Library -> Security -> Add -> [Project Name] Build Service_
- Assign the project build service account to the Endpoint Creators group (ensuring to select the Endpoint Creators group for your new project). This is done via Organisation-level settings:
_Organization Settings -> Security -> Permissions -> Endpoint Creators [Project Name] -> Members -> Add -> [Project Name] Build Service_
Alternative route to same result:
_Organization Settings -> Security -> Users -> [Project Name] Build Service -> Member Of -> Add -> Endpoint Creators [Project Name]_