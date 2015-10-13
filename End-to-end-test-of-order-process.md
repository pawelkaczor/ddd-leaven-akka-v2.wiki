End-to-end test of order process is located here: [SystemSpec](https://github.com/pawelkaczor/ddd-leaven-akka-v2/blob/master/e2e-tests/src/test/scala/ecommerce/tests/e2e/SystemSpec.scala). You can run it by executing following commands from sbt console: 

|:computer:|:information_source:|
|:---:|:---|
|  ```docker:stage``` |  prepare docker containers before executing the test |
| ```e2e:test``` | run the test |


- the system will be started automatically at the start of the test (each subsystem will be started as docker container)
- all docker containers started at the start of the test will be stopped and removed at the end of the test
- you can also run [SystemSpec](https://github.com/pawelkaczor/ddd-leaven-akka-v2/blob/master/e2e-tests/src/test/scala/ecommerce/tests/e2e/SystemSpec.scala) from your IDE manually but then you need to start the system by yourself. Please refer to [[Running virtualized system]] or [[Running the system on physical server]].

For description of individual commands executed during the test refer to [[Manual-testing-of-order-process]].