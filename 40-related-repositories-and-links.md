### 41.01 java-react

https://github.com/jorikVanLooy/cloud-devops

For the setup you need to create the 3 environments.
In these environments you'll need to define 3 variables
```
AZURE_SUBSCRIPTION_ID
AZURE_TENANT_ID
AZURE_CLIENT_ID --> client id from the output of the terraform pipeline
```
the environment names are dev, uat, prod.

After the initial setup you've got to run the pipeline.
To see the application you need to look at it via http. Https will break the application.
### 41.02 dotnet

https://github.com/jorikVanLooy/dotnet-devops-example

For the setup you need to create the 3 environments.
In these environments you'll need to define 3 variables
```
AZURE_SUBSCRIPTION_ID
AZURE_TENANT_ID
AZURE_CLIENT_ID --> client id from the output of the terraform pipeline
```
the environment names are dev, uat, prod.

After the initial setup you've got to run the pipeline
To see the application you need to look at it via http. Https will break the application.