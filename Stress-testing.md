Stress testing is easy thanks to [wrk](https://github.com/wg/wrk)!. 

### Configuration

[Stress test configuration](https://github.com/pawelkaczor/ddd-leaven-akka-v2/tree/master/commons/stress-test) is adjustable. There are a few configuration files:

- [requests.json](https://github.com/pawelkaczor/ddd-leaven-akka-v2/blob/master/commons/stress-test/requests.json) - contains a `test session` which is a list of requests to be sent one by one from each thread. Default test session represents a [sample order process](https://github.com/pawelkaczor/ddd-leaven-akka-v2/wiki/Manual-testing-of-order-process). Notice that you don't need to specify value of `reservationId`/`orderId`/`invoiceId` parameter as it will be generated automatically for each new run of the session. Notice also that it is possible to define `delay` parameter (in millis) for each request.

- [warmup.sh](https://github.com/pawelkaczor/ddd-leaven-akka-v2/blob/master/commons/stress-test/warmup.sh) - you must run it at least once before executing the actual stress test. The script configures ngingx (needed to run the test from wrk) and executes warm-up test using test session taken from `requests.json`  and using preconfigured settings (number of threads/connections, max number of sessions or test duration).

- [stress.sh](https://github.com/pawelkaczor/ddd-leaven-akka-v2/blob/master/commons/stress-test/stress.sh) - actual stress test

### Running
You don't need to install and configure wrk by yourself. We can use execute the stress test from docker container built from this [Dockerfile](https://github.com/pawelkaczor/ddd-leaven-akka-v2/blob/master/commons/stress-test/Dockerfile).

