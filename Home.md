Important notes:

* When creating tables, you MUST create a primary key.  EF will not let you edit/add data to tables otherwise

Useful links:

* Budget burn rate at: Public Folders ‎> Transportation Sector Reports ‎> Project Management‬ > Hours by Day

* jsreport.net:  https://jsreport.net/

* Making direct SQL queries with EF:  https://docs.microsoft.com/en-us/ef/ef6/querying/raw-sql

Regarding core-js issue:

* Current project has issues with core-js (possibility occurs when repo is re-cloned)
* Solution 1 (proven to work on one developer's machine)
  * Add "core-js": "2.6.5" to devDependencies in package.json
  * run command 'npm install' (optional: remove package-lock.json & node_modules for clean install)
  * run command 'npm run build' to check that the install succeeded
* Solution 2 (did not work on developer's machine, but may work in other instances; preferred if viable)
  * update all project's '@vue/*' dependencies
  * uninstall current core-js version
  * run command 'npm install' (optional: remove package-lock.json & node_modules for clean install)
  * run command 'npm run build' to check that the install succeeded

[Click here for Swaggerhub API documentation](https://app.swaggerhub.com/apis/ppatorno/iAM_Web_API/2.0.0-oas3)

