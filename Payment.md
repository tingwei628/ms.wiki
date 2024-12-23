```
Payment service
Payment executor
Payment service provider
Card schemes
Ledger
Wallet
Double-entry ledger system
```

```
PSP integration
Reconciliation
Handling processing delays
Handling failed payments
Exactly-once delivery
Consistency
Payment security
```

```
Idempotency keys have a time-to-live (TTL) or expiration period.
This means that after a certain period, the key may no longer be recognized as valid,
and a new key should be used.

Using idempotency keys is crucial in scenarios where network issues, timeouts,
or other errors can result in a client making the same API request multiple times.
It helps maintain consistency and avoids unintended side effects caused by duplicate requests.
```

```
Webhook Handling
Implement webhook handlers to listen for events such as payment_intent.succeeded or checkout.session.completed.
This allows your application to confirm the success of a payment and update the corresponding records.
```

```
Transaction Monitoring
Keep track of the transaction status in your application and ensure that you only proceed with actions (e.g., fulfilling an order)
when you receive confirmation from Stripe through webhooks that the payment was successful.
```


```
Handle Redirects Properly (for Checkout)
If you are using Stripe Checkout, ensure that you handle redirects and updates properly.
Make sure your application is configured to process the result of a successful payment and
avoid reprocessing the payment when a customer revisits the confirmation page.
```

```
Testing in the Stripe Test Environment
Use the Stripe test environment to simulate different scenarios, including 
- successful payments
- failed payments
- retries.
This allows you to test your application’s behaviour without affecting real customer transactions.
```