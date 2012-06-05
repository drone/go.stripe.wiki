Invoices are statements of what a customer owes for a particular billing period, including subscriptions, invoice items, and any automatic proration adjustments if necessary.

### The invoice object

Godoc:<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#Invoice

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#invoice_object

### Retrieve an existing invoice

Retrieves the invoice with the given ID.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

invoice, err := stripe.Invoices.Retrieve("in_rlYxhO6MDmG23j")
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#retrieve_invoice

### Retrieve an upcoming invoice

At any time, you can view the upcoming invoice for a customer. This will show you all the charges that are pending, including subscription renewal charges, invoice item charges, etc. It will also show you any discount that is applicable to the customer.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

invoice, err := stripe.Invoices.RetrieveCustomer("cus_Lt6VFhU30fptWh")
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#retrieve_customer_invoice

### List invoices

You can list all invoices, or list the invoices for a specific customer.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

invoices, err := stripe.Invoices.List()
```

Returns Invoices for the specified range:
```go
// get a list of 10 invoices, starting at position 40 in the list of invoices
invoices, err := stripe.Invoices.ListN(10, 40)
```

Returns Invoices for the specified customer:
```go
// get a list of 10 invoices, starting at position 40 in the list of invoices
invoices, err := stripe.Invoices.CustomerList("cus_Lt6VFhU30fptWh")
```

Returns Invoices for the specified customer and the specified range:
```go
// get a list of 10 invoices, starting at position 40 in the list of invoices
invoices, err := stripe.Invoices.CustomerList("cus_Lt6VFhU30fptWh", 10, 40)
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#list_customer_invoices