## Why my deployment didn’t work (no, the build server is not down)?

Teams will have any number of fanciful explanations for why their deployment failures are due to some other extraneous factors, but the reality can be found by the following:

1. Determine the “build Id” from the CI/CD Build Details tab in the Build Id column. 
2. The first number determines the build type: 1,000’s are Parameterized builds and 500,0X are auto deploys
1. Take the back end of the number, stripping off the 1,000 or 500,00X to determine the actual Jenkins Build Id
1. Go to Jenkins, either DEVOPS_SFDC_Auto_Build or DEVOPS_SFDC_Parameterized_Build, look for the Build Id from #2, hover over the number and select the Console Output option, to see how the build performed

There’s a ton of stuff going on in there, but you can see the result of the build following a section like below: setEnv:
***

[echo] build.xml VERSION 101.33...............<br>
     [echo] Environment          : UAT<br>
     [echo]         ServerURL    : https://work--UAT.my.salesforce.com<br>
     [echo]          username    : william.steele6@work.com.uat<br>
     [echo] deploy full location  : /var/lib/jenkins/workspace/DEVOPS_SFDC_Parameterized_Build/deploy<br>
     [echo]    deploy location    : /var/lib/jenkins/workspace/DEVOPS_SFDC_Parameterized_Build/deploy<br>
     [echo] deploy check location : ../deploy/check<br>
     [echo] repo full location    : /var/lib/jenkins/workspace/DEVOPS_SFDC_Parameterized_Build<br>
     [echo]      repo location    : /var/lib/jenkins/workspace/DEVOPS_SFDC_Parameterized_Build<br>
     [echo]         unpackaged    : Package_PROJECT-ENH-000716.xml<br>
     [echo]             branch    : PROJECT-ENH-000716<br>
     [echo]     release branch    : Release_19.9.1<br>
     [echo] =================================================<br>
***

There will be a success or failure message that can be reported back to the user.  Keep in mind that there may be a number of deployments that occur in the overall deployment job: 
1. Pre-destructive changes deployment (if a desctructiveChangePre.xml exists in the 19.X.1 folder
1. The main deploy from the 19.X.1 folder
1. Post-destructive changes deployment (if a desctructiveChange.xml exists in the 19.X.1 folder
1. 2nd Pre-destructive changes deployment (if a desctructiveChangePre.xml exists in the 19.X.2 folder
1. The secondary deploy from the 19.X.2 folder
1. 2nd Post-destructive changes deployment (if a desctructiveChange.xml exists in the 19.X.2 folder<br>
So make sure you are evaluating the proper section before reporting status—-on the #2 deployment is key/required

## Individual manual deploys (for feature branches)
There are 3 ways to deploy an individual package to ANY environment.
1. The branch will automatically be deployed to ENTSD whenever a push occurs to the branch
1. To manually deploy, you can use the “Deployment Control” Kanban view (set to the proper release date) and drag the Icon to the proper “Deploy to” Kanban column—can be accomplished just by changing the “Deploy Status” to the desired “Deploy to” field:![Deployment Control Initiate Deploy](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Deployment%20Control%20Manual%20Builds.png)
1. Use Jenkins to perform a VA_SFDC_Parameterized_Build per the following screen shots:
![Jenkins Dashboard](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Jenins%20Dashboard.png)
![Select the Build with Parameters](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Jenkins%20VA_SFDC_Parameterized_Build.png)
![Enter the Build Parameters and press build](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Jenkins%20Build%20Parameters.png)
## Full package deploys (to UAT, STAGING, and PROD)
There are 2 main ways to deploy the full package to ANY environment.
1. Merge all branch required into the release branch, either individual feature branches or merge branches, like “Acuman”, resolving any conflicts 
1. Either merge the Release branch to the UAT or STAGING branch, thus initiating aan auto deploy to either of those environments
1. Use Jenkins to perform a VA_SFDC_Parameterized_Build per the following screen shots:
![Build parameters for a UAT deploy](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Jenkins%20Parameterized%20Build%20to%20UAT.png)
## Perform Citizen Developer Extract
There are 2 ways to perform an extract from a specified environment, proceed with the following steps:
* To extract from the Salesforce UI perform the following:
1. Configure the Module Enhancement request per the following screen shot:
![Module Enhancement Configuration](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Perform%20Extract%20Configuration.png)
1. Use the “Deployment Control” Kanban view on the Module Enhancement (set to the proper release date) and drag the Icon to the proper “Extract Package” Kanban column—can be accomplished just by changing the “Deploy Status” to “Extract Package”:
![Perform Extract from Deployment Control](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Deployment%20Control%20Manual%20Extracts.png)
* Use Jenkins to perform a VA_SFDC_Parameterized_Extract per the following screen shots:
![Dashboard for Extracts](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Jenkins%20Dashboard-Extract.png)
![Select the VA_SFDC_Parameterized_Extract Job](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Jenkins%20VA_SFDC_Parameterized_Extract.png)
![Jenkins Parameters to perform the extract](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Jenkins%20Extracts%20Parameters.png)