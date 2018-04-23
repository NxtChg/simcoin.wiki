
Integration most often requires one or two activities:

1. accepting money from people
2. allowing people to withdraw

## Accepting Payments

### Payment Address

In Bitcoin the usual practice is to generate a new address for each customer.

In Simcoin we use [[paycodes|Address#Paycodes]] instead - special codes that tell you which customer sent the transaction to your main address.

So the first thing you need to do is to decide how you will identify your customers.

For example, if your customers already have a unique 4-byte integer key in the database - you're set! Just use that.

If your key is longer, then you will need to assign a separate, unique 4-byte code to each user.

If you don't have user accounts, then you will need to generate this code for each new order and then give the customer the corresponding address.

Paycode is part of the address, so to the customer it will look like a single address to pay to.

### Processing payments

Next, you need to process incoming payments.

## Sending Withdrawals

