## When building the PCI project, `fatal error LNK1104: cannot open file 'MSCOREE.lib'` appears.

- This assumes you've already installed other C++ pre-requisites, e.g. the correct Windows SDK version.
  - As of this writing, the correct SDK version is 10.0.17763.0.
- Make sure that you've installed the correct version of the v142 C++ components in the Visual Studio Installer's "Individual components" tab.
  - As of this writing, the correct toolchain version is 14.23.

## Issue in running app in IE 11

- To run the app in IE 11, we are using Babel for transpilation.
- By default Vue-Cli 3 does not transpile Vuetify code present in node_module. This causes Application to fail in IE 11
- To fix this, in `Babel.config.js` file, add
  ```
  {
    "presets": [
      [
        "@vue/app", 
        {
          "useBuiltIns": "entry"
        }
      ]
    ]
  }
  ```
  and import `import '@babel/polyfill'` in main.ts or main.js file.
- The above mentioned steps tells Babel to compile the ES6 code present in node_modules folder.
  - Note: Because we are using Vue-Cli 3, we did not install `babel-polyfill` (It comes with Vue-Cli 3)
  - For any older version of Vue-Cli first install `npm install babel-polyfill --save` and then configure `babel.config.js` and `main.ts/main/js` file.

## Vue router does not work in IIS

- Because vue uses virtual paths, IIS cannot resolve them and throws `404 resource not found` error.
- To fix this, add `https://www.iis.net/downloads/microsoft/url-rewrite` on the computer where IIS is installed.
- Then in the root folder add a web.config file with following code:
  ```
  <configuration>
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
  </configuration>
  ```
  - This will tell IIS that whenever it encounters an unknown url, redirect to `index.html` and this will in turn load up the `Vuejs` application and the `vuejs` application knows how to resolve the routes.

## First time application load takes a long time

- It happens because application pool warms up on the first call and `application_start()` takes time.
- To solve this install "Application Initialization" from "Windows Features":
  - Windows Features / Internet Information Services / World Wide Web Services / Application Development Features / Application Initialization
- In the concerned application pool, set 'Start Mode' 'always running'. 
- In the 'Advance Setting' of the website, set 'Preload Enabled' flag to 'true'.

## If Windows Authentication starts to throw error on development machine

- Then delete `bin` and `obj` folders present in the Web API application. After this, rebuild the solution

## C# Web APIs are not working on IIS. But they are running fine on localhost

- Turn on customError in web.config file to see the detailed errors coming from the web API
  ```
  <system.web>
      <customErrors mode="Off"/>
    </system.web>
  ```
- If the error is of some missing dll, use this link `https://docs.microsoft.com/en-us/dotnet/framework/configure-apps/how-to-enable-and-disable-automatic-binding-redirection` to turn on `Enable automatic binding redirects` for a web application.

## Windows Authentication

- For windows authentication to work, Enable `Windows Authentication` for Default Web Site and for the ClientApp
