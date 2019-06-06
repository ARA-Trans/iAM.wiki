## Installing Mongodb as a service (in a replica set mode) on the server
* download the msi file
* Install mongodb, follow the instructions, but deselect `Install as a service` checkbox. We ll do it manually
* Finish the installation
* Go to the path where MongoDb has been installed mostly under `C:\Program Files\MongoDB\Server\4.0`
* In the above mentioned directory, create `log` folder and `data` folder
* Create `data\db` folder under `C:\` drive. This is the default location of the database. It can be changed, but user has to give `--dbPath` command while creating the server.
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