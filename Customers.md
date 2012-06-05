### Create a new customer

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.CustomerParams{
	Email:  "george.costanza@mail.com",
	Desc:   "short, bald",
	Coupon: c1.Id,
	Plan:   p1.Id,
	Card:   &stripe.CardParams {
		Name     : "George Costanza",
		Number   : "4242424242424242",
		ExpYear  : 2014,
		ExpMonth : 12,
	},
}

customer, err := stripe.Customers.Create(&params)
```

Create a new customer object with an active credit card, using a Token.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.CustomerParams{
	Email:  "george.costanza@mail.com",
	Desc:   "short, bald",
	Coupon: c1.Id,
	Plan:   p1.Id,
	Token:  "tok_jOq0M8vJprCUUU",
}

customer, err := stripe.Customers.Create(&params)
```

List of parameters for Creating a Customer:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#CustomerParams

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#create_customer

### Retrieve an existing customer

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

customer, err := stripe.Customers.Retrieve("cus_Lt6VFhU30fptWh")
```

### Update a customer

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.CustomerParams{
	Desc: "Customer for site@stripe.com" }

customer, err := stripe.Customers.Update("cus_Lt6VFhU30fptWh", &params)
```

### Delete a customer

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

_, err := stripe.Customers.Delete("cus_Lt6VFhU30fptWh")
```

### List all customers

```go
customers, err := stripe.Customers.List()
```

List a range of customers:

```go
// get a list of 10 customers, starting at position 40 in the list of customers
customers, err := stripe.Customers.ListN(10, 40)
```