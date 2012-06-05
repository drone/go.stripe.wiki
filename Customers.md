Customer objects allow you to perform recurring charges and track multiple charges that are associated with the same customer. The API allows you to create, delete, and update your customers. You can retrieve individual customers as well as a list of all your customers.

### The Customer Object

Godoc:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#Customer

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#customer_object

### Create a new customer

Creates a new customer object.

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

Input Parameters:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#CustomerParams

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#create_customer

### Retrieve an existing customer

Retrieves the details of an existing customer. You need only supply the unique customer identifier that was returned upon customer creation.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

customer, err := stripe.Customers.Retrieve("cus_Lt6VFhU30fptWh")
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#retrieve_customer

### Update a customer

Updates the specified customer by setting the values of the parameters passed. Any parameters not provided will be left unchanged. For example, if you pass the card parameter, that becomes the customer's active card which will be used for all charges in future.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.CustomerParams{
	Desc: "Customer for site@stripe.com" }

customer, err := stripe.Customers.Update("cus_Lt6VFhU30fptWh", &params)
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#update_customer

### Delete a customer

Permanently deletes a customer. It cannot be undone.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

_, err := stripe.Customers.Delete("cus_Lt6VFhU30fptWh")
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#delete_customer

### List all customers

Returns a list of your customers. The customers are returned sorted by creation date, with the most recently created customers appearing first.

```go
customers, err := stripe.Customers.List()
```

By default, `List()` will only return 10 results at a time. To cycle through all Customers you can use `ListN()`, which accepts a `start` and `offset` parameter:

```go
// get a list of 10 customers, starting at position 40 in the list of customers
customers, err := stripe.Customers.ListN(10, 40)
```

Godoc:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#CustomerClient.List<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#CustomerClient.ListN

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#list_customers