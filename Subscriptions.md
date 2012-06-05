### Update a customer's subscription

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.SubscriptionParams {
	Plan: "basic",
	Prorate: true,
}

subscription, err := stripe.Subscriptions.Update("cus_Lt6VFhU30fptWh", &params)
```

Full list of parameters for updating Subscriptions:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#SubscriptionParams

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#update_subscription

### Cancel a customer's subscription

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

_, err := stripe.Subscriptions.Cancel("cus_Lt6VFhU30fptWh")
```