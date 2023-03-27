This is the technical writing portfolio of Jason Paradiso.

# Sample Stripe API Documentation
## Introduction
[Explain what Stripe is, and what's the API allows you to do] Use this API for financial services so you can take payment from customers.

## How to Connect to the Strip API.
[Explain how to connect] To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com to be able to fully access it.

## How to Authenticate to the Stripe API.
[Explain where to find the key, and where to put it.]
[Include a list of the types of authentication that are allowed with examples (https://stripe.com/docs/api/authentication is a good example)]

To get the Stripe API key:
1. Log into Stripe.
2. Search for api keys.
3. Select Developers > API Key.
4. Click ‘Reveal Test Key’ to show your ‘Secret Key’.
5. Click the test key to copy it.
6. In Postman, select the Environments tab.
7. Create a new environment (+ or ‘New’ button’ at the top).
8. Enter a descriptive name for the environment at the top.
9. Click in the ‘Variable’ column (Add new variable text).
10. Enter secret_key.
11. Click in the ‘Current Value’ column.
12. Paste the Stripe API key.
13. Click the ‘Save’ button to save the environment.
14. In the upper right-hand corner is a dropdown containing a list of your environments.
Select the environment that you just created.
15. Select the Collections tab.
16. Select the forked Stripe API (from Step 1).
The Collections > Authorizations page appears.
17. Ensure that Bearer Token is selected from the ‘Type’ dropdown.
There are many different types of authentication to choose from.
18. Enter {{secret_key}} in the ‘Token’ field.
When you enter the {{ a list of variables appears. You also select the {{secret_key}} option (the one with the E is for Environments).
19. Click ‘Save’ in the upper-right hand corner.
Your secret key is now ready to be used to authenticate your requests/calls.

## Requests & Responses of the Stripe API
[Explain what the requests that can be used, what you can expect in the response]

## Functionality
[This is the fun part - explain what you can do with this particular API.]

As a developer, using the Stripe API you can check credit card balances, create charges, work with customers, create different events and more.

As a developer, using the Stripe API you can:
1. Check credit card balances
2. Create charges
3. Create different events

### Balances
When you use this request, you’ll get the balance information for a specific credit card to determine whether it can be charged or not.

You can only use a `GET` operation, using the `_{{baseUrl}}/v1/balance_` endpoint.

### Responses
Responses will return standard codes.

Code `200 OK`

`{
    "object": "balance",
    "available": [
       {
            "amount": 0,
            "currency": "cad",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "cad",
            "source_types": {
                "card": 0
            }
        }
    ]
}
`


Code `400` bad request.

### Parameters
Parameter 1 - describe it - why do you use it, what does it do, what type is it, is it required or optional?