Prerequisites
------------------------------
All you need is Vagrant (with additional plugin) and Docker. 

Vagrant plugins:
 - https://github.com/emyl/vagrant-triggers


Building the system
------------------------------
~~~
sbt docker:stage
~~~

Running the system
------------------------------
~~~
cd e2e-tests
vagrant up
~~~

##### Useful commands

- `docker ps` - display running applications
- `vagrant up [<app-name>]` - run all or single application(s) (eg. vagrant up sales-write-front)
- `vagrant halt [<app-name>]` - stop all or single application(s)
- `vagrant docker-logs -f [<app-name>]` - display live logs from all or single application(s)
- `vagrant destroy -f [<app-name>]` - stop and remove container image of all or single application(s) 

##### sbt commands
- `redeploy` - command alias for rebuilding and restarting current application or whole system (if called from root project)

Testing the system
------------------------------

You are ready now to test the system. Please choose:
- [[Manual testing of order process]]
- [[End to end test of order process]]