We can test the system by sending commands and queries from command-line interface. We will use [http](https://github.com/jakubroztocil/httpie) - user-friendly command line HTTP client. To buy a product the client needs to send following commands to our e-commerce system:

1) Create reservation
  * `http :9100/ecommerce/sales Accept:text/plain Command-Type:ecommerce.sales.CreateReservation reservationId="r1" customerId="customer-1"`


2) Add product
  * `echo '{"reservationId": "r1", "product": { "snapshotId": { "aggregateId": "123456789", "sequenceNr": 0 }, "name": "DDDD For Dummies - 7th Edition", "productType": 1, "price": { "doubleValue": 10.0, "currencyCode": "USD"}}, "quantity": 1}' | http :9100/ecommerce/sales Accept:text/plain Command-Type:ecommerce.sales.ReserveProduct`

***
Steps 3 and 4 (see below) - big picture

![](https://raw.githubusercontent.com/pawelkaczor/ddd-leaven-akka-v2/master/project/diagrams/OrderingSystem.png)

***

3) Confirm reservation
  * `http :9100/ecommerce/sales Accept:text/plain Command-Type:ecommerce.sales.ConfirmReservation reservationId="r1"`

4) Pay
  * `echo '{"invoiceId": "r1", "orderId": "r1", "amount": { "doubleValue": 10.0, "currencyCode": "USD"}, "paymentId": "230982342"}' | http :9200/ecommerce/invoicing Accept:text/plain Command-Type:ecommerce.invoicing.ReceivePayment`
  * :bulb: If you do not pay within ~ 3 minutes, reservation will be canceled

5) Check read side
  * display reservation: `http :9110/ecommerce/sales/reservation/r1`
  * display shipment status: `http :9310/ecommerce/shipping/shipment/order/r1`


#### End-to-end test
This sample order process (as defined above) has been implemented as end-to-end test: [[https://github.com/pawelkaczor/ddd-leaven-akka-v2/wiki/End-to-end-test-of-order-process]]