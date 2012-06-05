A subscription plan contains the pricing information for different products and feature levels on your site. For example, you might have a $10/month plan for basic features and a different $20/month plan for premium features.

### The plan object

Godoc:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#Plan

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#plan_object

### Create a plan

You can create plans easily via the plan management page of the Stripe dashboard. Plan creation is also accessible via the API if you need to create plans on the fly.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.PlanParams{
	Id:       "gold",
	Name:     "Amazing Gold Plan",
	Amount:   2000,
	Currency: USD,
	Interval: stripe.IntervalMonth,
}

plan, err := stripe.Plans.Create(&param)
```

Input Parameters<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#PlanParams

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#create_plan

### Retrieve a plan

Retrieves the plan with the given ID.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

plan, err := stripe.Plans.Retrieve("gold")
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#retrieve_plan

### Update a plan

Updates the name of a plan. Other plan details (price, interval, etc.) are, by design, not editable.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

plan, err := stripe.Plans.Update("gold", "Super Insane Gold Plan") 
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#update_plan

### Delete a plan

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

_, err := stripe.Plans.Delete("gold") 
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#delete_plan

### List all plans

Returns a list of your plans.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

_, err := stripe.Plans.List() 
```

By default, `List()` will only return 10 results at a time. To cycle through all `Plans` you can use `ListN()`, which accepts a start and offset parameter:

```go
// get a list of 10 plans, starting at position 40 in the list of plans
_, err := stripe.Plans.ListN(10, 40) 
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#list_plans