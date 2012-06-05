To charge a credit or a debit card, you create a new charge object. You can retrieve and refund individual charges as well as list all charges. Charges are identified by a unique random ID.

### The charge object

Godoc:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#Charge

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#charge_object

### Create a new charge

To charge a credit card, you create a new charge object. If your API key is in test mode, the supplied card won't actually be charged, though everything else will occur as if in live mode. (Stripe assumes that the charge would have completed successfully).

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
```

Input Parameters:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#ChargeParams

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#create_charge

### Retrieve an existing charge

Retrieves the details of a charge that has previously been created. Supply the unique charge ID that was returned from your previous request, and Stripe will return the corresponding charge information. The same information is returned when creating or refunding the charge.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

charge, err := stripe.Charges.Retrieve("ch_v6WjgPCRA688c8")
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#retrieve_charge

### Refund a charge

Refunds a charge that has previously been created but not yet refunded. Funds will be refunded to the credit or debit card that was originally charged.

```go
charge, err := stripe.Charges.Refund("ch_v6WjgPCRA688c8")
```

You can optionally refund only part of a charge. You can do so as many times as you wish until the entire charge has been refunded.

```go
// refund $2 of the total $4
charge, err := stripe.Charges.RefundAmount("ch_v6WjgPCRA688c8", 200)
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#refund_charge

### List all charges

Returns a list of charges you've previously created. The charges are returned in sorted order, with the most recent charges appearing first.

```go
charges, err := stripe.Charges.List()
```

By default the Stripe API will return the most recent 10 charges. Use the `ListN` function to override the default behavior:
```go
charges, err := stripe.Charges.ListN(10, 30)
```

Return a list of all charges for a specific customer.
```go
charges, err := stripe.Charges.CustomerList("cus_Lt6VFhU30fptWh")
```

Return a List of charges for a specific customer, at the specific range.
```go
charges, err := stripe.Charges.CustomerListN("cus_Lt6VFhU30fptWh", 10, 30)
```

Godoc:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#ChargeClient.List<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#ChargeClient.ListN<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#ChargeClient.CustomerList<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#ChargeClient.CustomerListN

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#list_charges