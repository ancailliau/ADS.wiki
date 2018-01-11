Installation
------------

- Install Mono
- Install PostgreSQL
- Install RabbitMQ
- Building the software 

Running
-------

Ensure that you have a postgreSQL server up and running. 
Edit .config file to include the right connection string.
Start a RabbitMQ server

Go to the `bin/Debug` folder. 

Launching the server `UCLouvain.AmbulanceSystem.Server.exe`. You should see
something similar to:

    $ mono --debug ./UCLouvain.AmbulanceSystem.Server.exe
    Hello World!
    2018-01-11 10:01:47.5389 INFO Updating the database
    2018-01-11 10:01:47.9173 INFO Database migrated
    2018-01-11 10:01:48.0426 INFO Loading map...
    2018-01-11 10:01:48.0426 INFO Loading from cache
    2018-01-11 10:01:48.5609 INFO Loaded
    2018-01-11 10:01:48.5613 INFO Map Service initialized.
    2018-01-11 10:01:48.5613 INFO Loading map...
    2018-01-11 10:01:48.5620 INFO Loading from cache
    2018-01-11 10:01:48.9913 INFO Loaded
    2018-01-11 10:01:48.9913 INFO Map Service initialized.
    2018-01-11 10:01:49.0759 INFO Checking...

Launching the simulator `./UCLouvain.AmbulanceSystem.Simulator.exe`

    $ mono --debug ./UCLouvain.AmbulanceSystem.Simulator.exe
    2018-01-11 10:05:47.9926 INFO Starting simulator
    2018-01-11 10:05:48.1304 INFO Loading map...
    2018-01-11 10:05:48.1304 INFO Loading from cache
    2018-01-11 10:05:48.6783 INFO Loaded
    2018-01-11 10:05:48.6783 INFO Map Service initialized.
    2018-01-11 10:05:48.9760 INFO Adding ambulances
    2018-01-11 10:05:48.9811 INFO Sending (A1): [RegisterAmbulanceMessage: Identifier=A1, ListeningPort=mdt_A1, Latitude=50.83274, Longitude=4.311812]
    2018-01-11 10:05:48.9922 INFO Sending (A1): [AmbulanceStatusMessage: AmbulanceIdentifier=A1, Status=AvailableAtStation]
    2018-01-11 10:05:49.0014 INFO Sending (A1): UCLouvain.AmbulanceSystem.Core.Messages.NotInTrafficJamMessage
    [...]
    2018-01-11 10:05:49.6934 INFO Ambulances added
    2018-01-11 10:05:54.6966 INFO Start simulating incidents
    [...]

Server visualization
--------------------

Go to the folder `UCLouvain.AmbulanceSystem.ServerVisualization`, launch the webserver `xsp4 --address=127.0.0.1 --port=8080`. You can then access a visualization in the browser. 