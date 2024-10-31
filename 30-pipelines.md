### 31.01 terraform pipelines
We Have 3 seperate pipelines
- 1 for the dev environment, all the PR's are being build there.
- 1 for the uat env, if a PR gets merged we would deploy that code to uat
- 1 for the prod env, if a PR gets merged into main we would deploy to prod
all the pipelines output the client id for the dotnet app and the java-react application.
Take a note of this id, we need it for the application
### 31.02 application pipelines
It is the same for application in that way that there are 3 seperate pipelines.
- 1 for the dev environment with the PR deployed to it
- 1 for the uat environment with the dev branch deployed to it
- 1 for prod wich can be run manually if we wanted to release the code on the dev branch to prod.
The code will build and deploy automaticaly to its environments