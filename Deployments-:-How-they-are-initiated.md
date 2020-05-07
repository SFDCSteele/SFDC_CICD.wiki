There are numerous ways for deployments to occur.  This section will begin with a discussion of which deploys auto-magically occur through the wonders of a update to a branch in GitHub--either via a push to GitHub or a change to the branch in the GitHub UI.

***

## Auto (Magic) Deploy
Codeship monitors the VA GitHub instances for changes in branches, so anytime a branch changes, a deployment on Codeship is initiated.  The builder.sh script looks at the branch name to determine which deployment to perform.

* <b>Branch PROD</b>
  When there is a manual push to the PROD branch, the builder script determines that the branch is PROD, the environment variables are set for a FULL deployment the production environment
* **Branch Staging**
When there is a manual push to the Staging branch, the builder scripts determines that the branch is Staging, then environment variables are set for a FULL deployment the Staging environment
* **Branch UAT**
When there is a manual push to the UAT branch, the builder scripts determines that the branch is UAT, then environment variables are set for a FULL deployment the UAT environment
* **Branch ISITDTC**
When there is a manual push to the ISITDTC branch, the builder scripts determines that the branch is ISITDTC, then environment variables are set for a FULL deployment the ISITDTC environment
* **Branch PRODMIRROR**
When there is a manual push to the PRODMIRROR branch, the builder scripts determines that the branch is PRODMIRROR, then environment variables are set for a FULL deployment the PRODMIRROR environment
* **Branch TUAT**
When there is a manual push to the TUAT branch, the builder scripts determines that the branch is TUAT, then environment variables are set for a FULL deployment the TUAT environment
* **Branch Accenture, Acumen, DTCMerge, OBPI, VALERI** _**-- TRULY AUTOMAGIC --**_
When the the developer teams merge into their merge branch, the builder scripts determines that the branch is one of the above, then environment variables are set for a FULL deployment the ENTSD environment
* **Branch like "*-ENH-*"** _**-- TRULY AUTOMAGIC --**_
When the developer pushes to their feature branch, the builder scripts determines that the branch is one of the branches with the format "*-ENH-*", then environment variables are set for a PACKAGE deployment the ENTSD environment
* **None of the above** -- NO Deployment occurs<br>
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@@@@@@@ NO DEPLOY TO BE EXECUTED @@@@@@@@@@@
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

***

## Manual Deployments

There are three types of manual deployments:
1. Deployments to all upstream environments above ENTSD---these are initiated by opening a pull request to the appropriate branch and the completion of a successful merge, i.e. merging the Release_19.x.1 branch to the UAT branch
2. Deployment of a branch to a higher environment, not normally deployed to, like deploying a feature branch by itself to UAT, Staging, or even PRODUCTION
3. Re-deployment ---these deployments are required for any of the following reasons:
* There were too many deployments running at the same time, so one or more deployments timed out
* A pre-deployment step was missed, so the deployment failed
* There was a new permission set required, so the deploy user could complete the deployment, so the deployment failed
* Re-deploying for Step #2

***

Let's walk through how to perform the above:
### Deployments to ISITDTC, UAT, Staging, PROD, etc.

From GitHub:
* Select the branch you want to merge, usually the Release branch:
![From Branch deploy](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Deploy%20From%20Branch.png)
* Click the "New Pull Request" button
![New Pull Request](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Deploy%20New%20Pull%20Request.png)
* Enter Pull Details
![Pull Request Details](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Deploy%20Pull%20Details.png)
* Request the merge of the pull request -- showing no merge conflicts
![Request Merge](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Deploy%20Merge%20Pull%20Request.png)
* Complete merge request and the subsequent _AutoMagic Deployment_
![Confirm Merge Request](https://github.com/department-of-veterans-affairs/va-salesforce-master/blob/master/wiki/images/Deploy%20Confirm%20Merge.png)

***
