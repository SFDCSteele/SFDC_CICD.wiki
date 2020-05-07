# Overview

For the more complicated deployments, requiring components to be deployed ahead of others, or having the ability to remove components in the up-stream environments, the following process has been implemented to support that capability.

![Multi-Deploy Diagram](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/multiStepDeploy.png)

### Step 1

The first step in the process could be your entire deployment or a selection of metadata items that MUST exist in the environment BEFORE other metadata items are deployed. This deployment is initiated by placing the properly named package.xml in the Release_XX.1 folder in the src/build/Releases/Release_19.X.1 folder (as depicted in the graphic)

Package_VIEWS-ENH-000123.xml

### Step 2

To accomplish a second phase deployment, possibly deploying Apex classes or flows that require the existence of components that were deployed during step 1, please create a second package.xml (same name as in step 1) and place it in the second release folder src/build/Releases/Release_19.X.2 (see graphic)

Package_VIEWS-ENH-000123.xml

### Step 3

The final step in the existing deployment process, you have the opportunity to remove components to up-stream environments by simply placing a destructiveChanges.xml file in the Release 1 folder (src/build/Releases/Release_19.X.1).

destructiveChanges.xml
