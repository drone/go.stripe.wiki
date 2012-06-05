### Create a new invoice item

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.InvoiceItemParams {
	Customer : "cus_Lt6VFhU30fptWh",
	Amount   : 2000,
	Currency : "usd",
	Desc     : "One-time setup fee",
}

item, err := stripe.InvoiceItems.Create(&params)
```

Full list of parameters for creating an Invoice Item:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#InvoiceItemParams

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#create_invoiceitem

### Retrieve an existing invoice item

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

item, err := stripe.InvoiceItems.Retrieve("ii_LL5ruCWcwjqQIQ")
```

### Update an invoice item

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.InvoiceItemParams {
	Amount   : 1500,
	Desc     : "Customer for site@stripe.com"
}

item, err := stripe.InvoiceItems.Update("ii_LL5ruCWcwjqQIQ", &params)
```

### Delete an invoice item

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

_, err := stripe.InvoiceItems.Delete("ii_LL5ruCWcwjqQIQ")
```

### List all invoice items

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

items, err := stripe.InvoiceItems.List()
```

List for the specified range:
```go
// get a list of 10 invoice items, starting at position 40 in the list of invoice items
items, err := stripe.InvoiceItems.ListN(10, 40)
```

List for the specified Customer:
```go
items, err := stripe.InvoiceItems.CustomerList("cus_Lt6VFhU30fptWh")
```

List for the specified Customer and range:
```go
items, err := stripe.InvoiceItems.CustomerList("cus_Lt6VFhU30fptWh", 10, 40)
```