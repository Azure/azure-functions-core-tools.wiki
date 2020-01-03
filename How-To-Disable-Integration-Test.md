The integration test takes place on each CI/CD.
It creates resources in **Simple Batch** Subscription and possibly creates resources in the following resource groups:
- CoreToolsE2eTestsWin
- CoreToolsE2eTestsLinux
- CoreToolsE2EWin*
- CoreToolsE2ELinux*

This will add a minute or two in each build process.

To disable integration test, set `ENABLE_DEPLOYMENT_TEST` variable to `false` in [Azure DevOps Pipeline](https://azfunc.visualstudio.com/Azure%20Functions/_build?definitionId=11&_a=summary)