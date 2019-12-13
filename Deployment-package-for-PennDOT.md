## Creating a C# package
* Publish the BridgeCare application
* In the `publish` folder, go to 'bin' folder and delete 'PCI.dll' and 'PCI.pdb'
* If PennDOT is deploying the C# application with PCI dlls, the website is not working. So, delete those from the `bin` folder.
* We send 3 different packages of the C# application. For Dev, Stage and Prod. They are the same package, just create 3 copies and name them accordingly. 
* Don't worry about the connection string. PennDOT take cares of that.
* PennDOT will need an esec.config file with the following information:
```
<ESECConfig>
  <add key="ESECBaseAddress" value="https://oidcservicessyst.penndot.gov/affwebservices/CASSO/oidc/BAMS/"/>
  <add key="ESECClientID" value="{Client ID}"/>
  <add key="ESECClientSecret" value="{Client Secret}"/>
  <add key="ESECRedirect" value="{Redirect URI}"/>
</ESECConfig>
```
The client secret has been omitted for security.
The client ID will be:

For DEV and TEST: a56bb9d5-190d-4873-afea-0767d82dd91c

For PROD: 37db8371-3f80-45d4-a4bd-48c080b2865a

The redirect URI will be one of the following:

For DEV: https://www.bamsdev.penndot.gov/Authentication/

For TEST: https://www.bamssyst.penndot.gov/Authentication/

For PROD: https://www.bams.penndot.gov/Authentication/

## Creating a Nodejs Package
* Take out `.vscode` and 'node_module' folder.
* For the DEV and SYST builds, ensure that the tenth line of the file authorization/authorizationConfig.js is:
```
clientId: 'a56bb9d5-190d-4873-afea-0767d82dd91c'
```
* For the PROD build, modify the tenth line of the file authorization/authorizationConfig.js to:
```
clientId: '37db8371-3f80-45d4-a4bd-48c080b2865a'
```
* Send the rest of the package to PennDOT.
* For nodejs also, we will create 3 different folders with different names but all these will have the same code.

## Creating a Vuejs package
* Go to .env.production file of the Vuejs app
* Change the urls to 
```
VUE_APP_URL = https://iam-bridgecare-apis.dev.penndot.gov
VUE_APP_NODE_URL = https://iam-bridgecare-node.dev.penndot.gov
```
* Go to the src/oidc-config.ts file of the Vuejs app
* Change the third and fourth lines to:
```
clientId: 'a56bb9d5-190d-4873-afea-0767d82dd91c'
redirectUri: 'https://www.bamsdev.penndot.gov/Authentication/'
```

* Run `npm run build-prod`
* This will be the vuejs app for PennDOT Dev server
* Now, change the urls to 
```
VUE_APP_URL = https://iam-bridgecare-apis.test.penndot.gov
VUE_APP_NODE_URL = https://iam-bridgecare-node.test.penndot.gov
```
* Change the third and fourth lines of oidc-config.js to:
```
clientId: 'a56bb9d5-190d-4873-afea-0767d82dd91c'
redirectUri: 'https://www.bamssyst.penndot.gov/Authentication/'
```
* Run `npm run build-prod` again
* This will create a package for PennDOT `Test (SysT)`server
* Change the urls again to 
```
VUE_APP_URL = https://iam-bridgecare-apis.penndot.gov
VUE_APP_NODE_URL = https://iam-bridgecare-node.penndot.gov
```
* Change the third and fourth lines of oidc-config.js to:
```
clientId: '37db8371-3f80-45d4-a4bd-48c080b2865a'
redirectUri: 'https://www.bams.penndot.gov/Authentication/'
```
* Run `npm run build-prod`
* This will create a package for PennDOT production server.

## For our deployment server
```
VUE_APP_URL = https://apis.iam-deploy.com
VUE_APP_NODE_URL = https://node-apis.iam-deploy.com
```
* The third and fourth lines of oidc-config.js should be:
```
clientId: 'a56bb9d5-190d-4873-afea-0767d82dd91c'
redirectUri: 'https://iam-deploy.com/Authentication/'
```
* This is the required host for our iam-deploy site when we deploy to our demo server

## Some common errors
* If no page is working correctly and PennDOT is getting 'Network Error'
* Potential solution - Check the `bin` folder. Make sure `PCI` dlls are not there

* If none of the APIs are working
* Potential solution: Check the API calls from Dev tools. Make sure they are trying to connect to the correct urls
* Means if PennDOT is running application in Dev server, the API should contain `dev` in them

## MongoDB backup

* In order to create a MongoDB backup, open cmd as an Admin
* Go to: 'Program Files\MongoDB\Server\4.0\bin'
* run to command 'mongodump'
* This will create a `dump` folder inside `bin` folder
* Inside `dump`folder, we are interested in only `BridgeCare` database. 
* So delete any other database mostly there will be `admin` db, delete that folder
* Now, on PennDOT server, run `mongodump`
* This will be backup of their database. Ask them to take 'dump'folder out of `bin` and save it somewhere
* Send the `dump` folder which we have created on our server to PennDOT and ask them to copy it inside `Program Files\MongoDB\Server\4.0\bin`
* On PennDOT machine open `cmd`as an Admin, navigate to `Program Files\MongoDB\Server\4.0\bin`
* In that path run `mongorestore` command
* It will restore the database.
* Important note: This restore will append the data, it will not delete the existing data.
* So, before restore, we can ask PennDOT to `remove all documents` from the `BridgeCare` database
* We already have the backup of their data. So, there is no risk of loosing it
* After restoring the MongoDB, empty `networks` collection and `scenarios` collection.
* We will load them by clicking the buttons on the UI of scenario page. This way we will get the latest network and scenarios from MS SQL