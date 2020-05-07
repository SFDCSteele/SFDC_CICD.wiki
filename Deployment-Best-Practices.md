You are looking for the steps requested to ensure you have the smoothest of deployments for any given sprint/release cycle? Here are some of the practices that we have found based on over a year of 400-600 deployments per sprint.

* First, and foremost, ensure that you have your sandboxes refreshed from production after the most recent release and before your development cycle commences.  You'll need to submit a Case to the DTC to ensure this occurs.
* Second, and nearly as important, ensure that your Module Enhancement has the correct updates, like user stories, so it moves beyond the "New" status and it is also for the current sprint/release.  This will ensure you have a current GitHub branch, based on the most recently deployed release to production.

### The above practices will give you the best footing to start your sprint/release cycle

The following are recommendations that, if followed, will help you continue down the path to a more easy deployment cycle!

* After your feature branch is created, begin pushing updates to it early.  Don't wait until the end and push your entire package, then you'll have to sort through any/all errors that you may encounter.  If you push regularly, even daily, you can fix smaller discrepancies in a more agile manner and remove the need for an all-hands-on-deck scenario to correct potentially dozens (even hundreds) of errors (yes, there are some deployments that have faced that challenge)
* Pushing early and regularly will also let you see if there are any issues with your Apex test classes (if you have them), and correct those before the final push
* Validate your feature branch and merge branch deployments in ENTSD to ensure everything was deployed as you expected and there are no other teams have deployed something that has interfered with your good work
* With the one above, take the time to double check your deployment before it goes to UAT--run a cursory validation to reassure yourself that your package remains intact
* Take the offer to deploy from GitHub to your SIT box using the CI/CD server.  This will ensure that your package is deployable using the automation that is used for every deployment--right at the start.  It will also remove the need for you to deploy it yourself.  You push it to GitHub, it appears in your SIT sandbox, voila!
* During your development cycle take the time to create a draft pull request from the release or merge branch to get a peek into any potential merge conflicts that you can resolve ahead of time--thus again removing a all-hands-on-deck scenario at the 11th hour!
* Clean your branch of unnecessary files that you may have inadvertently placed in your branch that will cause merge conflicts up the chain.  Some files may be: .gitignore, your version of the build.properties & build.xml---anything that will cause a manual intervention in some future merge cycle

### Citizen Developers

For those brave Citizen Developers that are part of our release ecosystem and are having the DTC extract change sets for you to push into GitHub, here are some helpful tips to make that process more fluid:

* Changeset creation: Ensure the NAME does not have any special characters like '('.  Also, if you could use underscores '_' instead of spaces, the automation server runs more efficiently and no manual intervention is required
* Changeset creation: PLEASE ensure that the changeset is NOT deployed. The metadata api cannot pull a closed or deployed changeset, so manual intervention is required to clone the changeset, so it can be pulled
* On your module enhancement: help the DTC to update your module enhancement to have the proper sandbox name (all caps) and changeset name in the deployment section of the form, so the automation can be properly initiated from there
* Once these items are complete and an extract is initiated, it will do the following:
1. Pull tha chanciest from the sandbox (if one is provided)
2. Create a properly named package.xml from the changeset
3. Pull the components based on the newly created package.xml
4. Push the entire package into your GitHub branch
5. Finally, initiate a deploy to ENTSD

Please let myself (wsteele@salesforce.com) or the DTC if you have questions or would like additional details added to these best practices---thank you