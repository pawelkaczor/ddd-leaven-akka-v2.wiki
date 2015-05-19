End-to-end test of order process is located here: [SystemSpec](e2e-tests/src/test/scala/ecommerce/tests/e2e/SystemSpec.scala). You can run it by executing following command from sbt console. **You don't need to start the system before running the test as it will by started automatically!**

~~~
e2e:test
~~~

Virtualized system that was started before the test will be stopped and removed at the end of the test.

You can also run [SystemSpec](e2e-tests/src/test/scala/ecommerce/tests/e2e/SystemSpec.scala) from your IDE manually but then you need to start the system by yourself. Please refer to [[Running virtualized system]] or [[Running the system on physical server]].

For description of individual commands executed during the test refer to [[Manual-testing-of-order-process]].