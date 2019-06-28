# Pre-requisites
* IIS 10.0
* IIS URL Rewrite extension – https://www.iis.net/downloads/microsoft/url-rewrite
* latest node.js v7.4.0 x64 binaries – https://nodejs.org
* latest iisnode v0.22.1 x64 – https://github.com/tjanczuk/iisnode/releases/download/v0.2.21/iisnode-full-v0.2.21-x64.msi

# Deployment steps

* Copy the Node js project and put it in the server
* Open command prompt and navigate to the root of the Node js project folder
* Run npm Install

## Setting up website for node js

* Open IIS and create a new Website
* Give it a name, and add sn application pool for it. Point the website to the Nodejs project directory
* Go to application pool settings and select “No Managed Code” and “Classic” from the settings
* Select a port over either http or https
* Give `Host Name`. Example - `iisnode.local`
* Go to the path `C:\Windows\System32\drivers\etc` and open `hosts` file
* At the bottom of the file add `127.0.0.1        iisnode.local`
* Run the Website. It should work.
* If you are providing a DNS name, then there is no need to edit the `hosts` file.

## Some potential errors

* Application pool might not have read/write permission for the node js project directory. It can give error.
  * To resolve this - Right click on the website and click `Edit permissions`. Under security TAB add user `IIS_IUSRS` and give the user Read/Write/Modify access

* To run the node application in IIS. A web.config file is required at the root of the directory. It will look something like this -
```
<configuration>
    <system.webServer>

        <!-- indicates that the app.js file is a node.js application
        to be handled by the iisnode module -->

        <handlers>
            <add name="iisnode" path="app.js" verb="*" modules="iisnode" />
        </handlers>

        <rewrite>
            <rules>
                <rule name="sendToNode">
                    <match url="/*" />
                    <action type="Rewrite" url="app.js" />
                </rule>
            </rules>
        </rewrite>
		
		<iisnode node_env="production" nodeProcessCommandLine="C:\Program Files\nodejs\node.exe" />

    </system.webServer>
</configuration>
```

* 