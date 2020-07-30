# Package Deployments

All deployments will need to create a package.xml and store it in the folder ./src/Releases/Release_yymmdd

## Developers

Each developer creates their own package.xml with the elements that are part of their deployment.  These package.xml's are used deploy to deploy via a "Package" deployment.  

## Upstream Deployments

"Full" deployments will combine all package.xml's found in the above release folder in to a single package.xml and uses that package.xml to create a combined zip for all the files that are part of the combine package.xml

![Package Processing](https://github.com/SFDCSteele/SFDC_CICD/blob/master/wiki/images/Deployment%20Packages.png)

* the packaging script is found in the build.xml under the "createFullPackage" target.