Subscriptions allow you to charge a customer's card on a recurring basis. A subscription ties a customer to a particular plan you've created.

### The subscription object

Godoc:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#Subscription

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#subscription_object

### Update a customer's subscription

Subscribes a customer to a plan, meaning the customer will be billed monthly starting from signup. If the customer already has an active subscription, we'll update it to the new plan and optionally prorate the price we charge next month to make up for any price changes.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.SubscriptionParams {
	Plan: "basic",
	Prorate: true,
}

subscription, err := stripe.Subscriptions.Update("cus_Lt6VFhU30fptWh", &params)
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#update_subscription

### Cancel a customer's subscription

Cancels the subscription if it exists.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

_, err := stripe.Subscriptions.Cancel("cus_Lt6VFhU30fptWh")
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#cancel_subscription