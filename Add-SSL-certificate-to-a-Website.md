* Download `ACME letsencrypt` for windows and keep the downloaded folder in a directory. Or copy the folder `ACME_SSL` present in the path `C:\inetpub\ACME_SSL` on the ARA's azure server
* Open powershell in admin mode and navigate to the `ACME_SSL` folder
* Run command `./letsencrypt.exe`
* This will give few options such as : - 
 ```
 N: Create new certificate
 M: Create new certificate with advanced option
 L: List scheduled renewals
 R: Renew scheduled
 S: Renew specific
 A: Renew *all*
 V: Revoke certificate
 C: Cancel scheduled renewal
 X: Cancel *all* scheduled renewals
 T: (Re)create scheduled task
 Q: Quit
```
* Choose option `N`
* Then you will be presented with : -
```
 [INFO] Running in Simple mode

 1: Single binding of an IIS site
 2: SAN certificate for all bindings of an IIS site
 3: SAN certificate for all bindings of multiple IIS sites
 4: Manually input host names
 C: Cancel
```
* If you want to provide SSL for a particular website, choose option `4`
* This will ask you to enter the list of host names : - 
``` Enter comma-separated list of host names, starting with the primary one: iam-deploy.com,apis.iam-deploy.com,node-apis.i
am-deploy.com
```
* In the next step the list of websites will come up : -
```
 5: BridgecareNodeApp
 1: Default Web Site
 3: VueApp
```
* Choose the one for which you want SSL certificate
* And that's it