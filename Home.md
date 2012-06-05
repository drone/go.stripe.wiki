go.stripe is a simple wrapper around the [Stripe REST API](https://stripe.com/docs/api), written using Google's [Go programming language](http://www.golang.org).

### Getting Started

You will need to download the `go.stripe` library using the `go get` command:

```
go get https://github.com/bradrydzewski/go.stripe
```

And then include the package in your imports:

```go
import (
    "github.com/bradrydzewski/go.stripe"
)
```

### Authenticating

In order to use the `go.stripe` API you will need to create an account with stripe.com, and obtain an Secret Key. You must set this key (in `main()` or `init()`) by invoking the following function:

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")
```

Or you can specify your Secret Key in environment variable `STRIPE_API_KEY`, and then invoke the following function:

```go
stripe.GetEnv()
```

### REST APIs

* [Customers](https://github.com/bradrydzewski/go.stripe/wiki/Customers)
* [Charges](https://github.com/bradrydzewski/go.stripe/wiki/Charges)
* [Coupons](https://github.com/bradrydzewski/go.stripe/wiki/Coupons)
* [Invoices](https://github.com/bradrydzewski/go.stripe/wiki/Invoices)
* [InvoiceItems](https://github.com/bradrydzewski/go.stripe/wiki/Invoice-Items)
* [Plans](https://github.com/bradrydzewski/go.stripe/wiki/Plans)
* [Subscriptions](https://github.com/bradrydzewski/go.stripe/wiki/Subscriptions)
* [Tokens](https://github.com/bradrydzewski/go.stripe/wiki/Tokens)