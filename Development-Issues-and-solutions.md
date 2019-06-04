## Issue in running app in IE 11
* To run the app in IE 11, we are using Babel for transpilation.
* By default Vue-Cli 3 does not transpile Vuetify code present in node_module. This causes Application to fail in IE 11
* To fix this, in `Babel.config.js` file, add `{
  "presets": [
    [
      "@vue/app", 
      {
        "useBuiltIns": "entry"
      }
    ]
  ]
}`
and import `import '@babel/polyfill'` in main.ts or main.js file.
* The above mentioned steps tells Babel to compile the ES6 code present in node_modules folder.
- Note: Because we are using Vue-Cli 3, we did not install `babel-polyfill` (It comes with Vue-Cli 3)
- For any older version of Vue-Cli first install `npm install babel-polyfill --save` and then configure `babel.config.js` and `main.ts/main/js` file.

## Vue router does not work in IIS
* Because vue uses virtual paths, IIS cannot resolve them and throws `404 resource not found` error.
* To fix this, add `https://www.iis.net/downloads/microsoft/url-rewrite` on the computer where IIS is installed.
* Then in the root folder add a web.config file with following code:
* `<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="Handle History Mode and custom 404/500" stopProcessing="true">
            <match url="(.*)" />
            <conditions logicalGrouping="MatchAll">
              <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
              <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
            </conditions>
          <action type="Rewrite" url="index.html" />
        </rule>
      </rules>
    </rewrite>
      <httpErrors>     
          <remove statusCode="404" subStatusCode="-1" />                
          <remove statusCode="500" subStatusCode="-1" />
          <error statusCode="404" path="/survey/notfound" responseMode="ExecuteURL" />                
          <error statusCode="500" path="/survey/error" responseMode="ExecuteURL" />
      </httpErrors>
      <modules runAllManagedModulesForAllRequests="true"/>
  </system.webServer>
</configuration>`
* This will tell IIS that whenever it encounters an unknown url, redirect to `index.html` and this will in turn load up the `Vuejs` application and the `vuejs` application knows how to resolve the routes.

## First time application load takes a long time
* It happens because application pool warms up on the first call and `application_start()` takes time.
* To solve this install 'Application Initialization' from `Window features`.
Windows Features > Internet Information Services > World Wide Web Services > Application Development Features > Application Initialization
* In the concerned application pool, set 'Start Mode' 'always running'. 
* In the 'Advance Setting' of the website, set 'Preload Enabled' flag to 'true'.

## If Windows Authentication starts to throw error on development machine
* Then delete `bin` and `obj` folders present in the Web API application. After this, rebuild the solution

## Installing Mongodb as a service (in a replica set mode) on the server
* download the msi file
* Install mongodb, follow the instructions, but deselect `Install as a service` checkbox. We ll do it manually
* Finish the installation
* Go to the path where MongoDb has been installed mostly under `C:\Program Files\MongoDB\Server\4.0`
* In the above mentioned directory, create `log` folder and `data` folder
* open command prompt in admin mode and go to the path `C:\Program Files\MongoDB\Server\4.0\bin`
* Now, run the following command - `mongod --logpath="C:\Program Files\MongoDB\Server\4.0\log\mongod.log" --install --serviceUser mongodb --replSet r1`
* In the above command, the user is `mongodb`, `logpath` is required and `--replSet` is to start the service as a replica set.
* Now open task manager as an admin -> go to Services Tab and search for MongoDb.
* Right click on MongoDb and select `open services`. A new window will open. Search for MongoDB and double click.
* A pop-up will open. Click on `Log On` Tab. Select `Local System account`.
* Now start the service.
* The MongoDB as a service is running now.
* You can check that by heading back to the command prompt. Under the path `C:\Program Files\MongoDB\Server\4.0\bin`. Run `mongo`
* This will open up a mongo shell