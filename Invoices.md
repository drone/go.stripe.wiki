### Retrieve an existing invoice

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

invoice, err := stripe.Invoices.Retrieve("in_rlYxhO6MDmG23j")
```

### Retrieve an upcoming invoice

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

invoice, err := stripe.Invoices.RetrieveCustomer("cus_Lt6VFhU30fptWh")
```

### List invoices

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

invoices, err := stripe.Invoices.List()
```

List a range of Invoices:
```go
// get a list of 10 invoices, starting at position 40 in the list of invoices
invoices, err := stripe.Invoices.ListN(10, 40)
```

List Invoices for a specified Customer:
```go
invoices, err := stripe.Invoices.CustomerList("cus_Lt6VFhU30fptWh")
```

List Invoices for a specified Customer and range:
```go
invoices, err := stripe.Invoices.CustomerList("cus_Lt6VFhU30fptWh", 10, 40)
```