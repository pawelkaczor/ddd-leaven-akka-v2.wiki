Prerequisites
------------------------------

#### Event Store (EventStore)

[Download](http://docs.geteventstore.com/introduction/) and install EventStore manually or simply start docker container from command-line:
~~~
docker run --name ecommerce-event-store -d -p 2113:2113 -p 1113:1113 -e EVENTSTORE_RUN_PROJECTIONS=All -e EVENTSTORE_START_STANDARD_PROJECTIONS=true eventstore/eventstore
~~~

##### EventStore projections
Run [create-projections](https://github.com/pawelkaczor/ddd-leaven-akka-v2/blob/master/commons/create-projections) script.

#### View Store (PostgreSQL)
Install manually or start docker container from command-line:
~~~
docker run --name sales-view-store -d -p 5432:5432 postgres
~~~

:bulb: Postgresql console: `psql -h localhost -p 5432 -U postgres`


Building the system
------------------------------
~~~
sbt stage
~~~

Running the system
------------------------------

As there are multiple applications per subsystem, running/monitoring the whole system is not straightforward. If you want to start the system as quickly as possible just run [run-all](https://github.com/pawelkaczor/ddd-leaven-akka-v2/blob/master/commons/run-scripts/run-all) bash script. But I would recommend you to configure [supervisord](http://supervisord.org/) to include [supervisord-configs](https://github.com/pawelkaczor/ddd-leaven-akka-v2/tree/master/commons/supervisord-configs) directory and use `supervisorctrl` command-line tool to start/restart/stop all services.

Testing the system
------------------------------

You are ready now to test the system. Please choose:
- [[Manual testing of order process]]
- [[End to end test of order process]]