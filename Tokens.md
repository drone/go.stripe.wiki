Often you want to be able to charge credit cards without having to hold sensitive card information on your own servers. Stripe.js makes this easy in the browser, but you can use the same technique in other environments with our card token API.

### The token object

Godoc<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#Token

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#token_object

### Create a card token

Creates a single use token that wraps the details of a credit card. This token can be used in place of a credit card dictionary with any API method. These tokens can only be used once: by creating a new charge object, or attaching them to a customer.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

params := stripe.TokenParams {
	Currency: "usd",
	Card: &stripe.CardParams {
		Name     : "George Costanza",
		Number   : "4242424242424242",
		ExpYear  : 2014,
		ExpMonth : 12,
	},
}

token, err := stripe.Tokens.Create(&params)
```

Input Parameters<br/>
http://go.pkgdoc.org/github.com/bradrydzewski/go.stripe#TokenClient.Create

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#create_token

### Retrieve an existing card token

Retrieves the card token with the given ID.

```go
stripe.SetKey("vtUQeOtUnYr7PGCLQ96Ul4zqpDUO4sOE")

token, err := stripe.Tokens.Retrieve("tok_jOq0M8vJprCUUU")
```

Official Stripe Documentation:<br/>
https://stripe.com/docs/api#retrieve_token