### Create a new charge

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.ChargeParams{
    Desc:     "Calzone",
    Amount:   400,
    Currency: "usd",
    Card:     &stripe.CardParams {
        Name     : "George Costanza",
        Number   : "4242424242424242",
        ExpYear  : 2014,
        ExpMonth : 12,
    },
}

charge, err := stripe.Charges.Create(&params)
```

You can also create a charge using a Card Token:
```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.ChargeParams{
	Desc:     "Calzone",
	Amount:   400,
	Currency: USD,
	Token:    "tok_jOq0M8vJprCUUU",
}

charge, err := stripe.Charges.Create(&params)
```

Or you can create a charge for an existing Customer:
```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.ChargeParams{
	Desc:     "Calzone",
	Amount:   400,
	Currency: USD,
	Customer: "cus_wfMI37i6TrZZtN",
}

charge, err := stripe.Charges.Create(&params)
```

Full list of parameters for creating a Charge:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#ChargeParams

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#create_charge

### Retrieve an existing charge

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

charge, err := stripe.Charges.Retrieve("ch_v6WjgPCRA688c8")
```

### Refund a charge

```go
charge, err := stripe.Charges.Refund("ch_v6WjgPCRA688c8")
```

Partially refund a charge:

```go
// refund $2 of the total $4
charge, err := stripe.Charges.RefundAmount("ch_v6WjgPCRA688c8", 200)
```

### List all charges

```go
charges, err := stripe.Charges.List()
```

List a range of charges:
```go
// get a list of 10 charges, starting at index 40
charges, err := stripe.Charges.ListN(10, 30)
```

List charges for a specific customer:
```go
charges, err := stripe.Charges.CustomerList("cus_Lt6VFhU30fptWh")
```

List charges for a specific customer and range:
```go
charges, err := stripe.Charges.CustomerListN("cus_Lt6VFhU30fptWh", 10, 30)
```