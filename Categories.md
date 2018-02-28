# Categories

## Default categories:

* Income [id: "income", class: "cat-income"]
    * matches all transactions with a credit amount above 0
* Main Income [id: "main-income", class: "main-income]
    * You should configure this one as you see fit
* Expenditure [id: "exp", class: "cat-exp"]
    * matches all transactions with a debit amount above 0
* Refunds [id: "refunds", class: "cat-refunds"]
    * Matches "DEBIT" type transactions whose credit amount is above 0. This is how refunds show up in my bank statements, but there is no guarantee that your bank will do the same. 

## Rules:

Example:
```
   {
      "name": "Rent",
      "category_rules": {
        "txn_type": {
          "rules": [
            ["=", "SO"]
          ]
        },
        "txn_desc": {
          "mode": "1001",
          "rules": [ [ "=~", "YOUR LANDLORD'S NAME" ] ]
        }
      },
      "className": "cat-rent",
      "id": "rent"
    },
```

The `category_rules` property is how you configure which transactions match a category.
They take one or more of the following properties:
* `txn_type` (string) - The transaction type 
* `txn_desc` (string) - the description
* `txn_src`  (string) - the source the transaction was imported from
* `txn_amount_credit` (number) - the credit amount.
* `txn_amount_debit` (number) - the credit amount.
* `txn_day` (number) - day of the month the transaction was made.

Each object above takes an array of arrays containing an operator and a value.
The allowed operators for numbers are: `=`, `!=`, `>`, `<`, `>=`, `<=`.
The allowed operators for strings are: `=`, `!=`, `=~` (matches), '!~` (doesn't match)

If the `mode` is not given or is set to `1001` (strict), all rules for a given property have to match. If it's set to `1002` (flex), one of the rules has to match.

### Examples:

```
        "txn_type": {
          "rules": [
            ["=", "SO"]
          ]
        },
        "txn_desc": {
          "mode": "1001",
          "rules": [ [ "=~", "YOUR LANDLORD'S NAME" ] ]
        }
```
This will match all transactions whose type is "SO" and description matches "YOUR LANDLORD'S NAME".

For example it will match the following: `£1500 SO YOUR LOUR LANDLORD'S NAME`
But not the following: `£100 SO SOME OTHER STANDING ORDER`

```
"txn_amount_debit": { "mode": "1001", rules: [ [ ">=", 100 ], [ "<=", 200 ] ] }
```

This will match all transactions whose debit amount is between £100 and £200 inclusive.
For example it will match the following:

`PLUSHIES DEB £150` `PIZZAS DEB £100` `ELECTRIC DD £40`
But not `MORE PLUSHIES DEB £1000`

```
       "txn_desc": {
          "mode": 1002,
          "rules": [
            ["=~", "VIRGIN MEDIA"],
            ["=~", "BT"]
          ]
        },
```
This will match transactions whose description matches "VIRGIN MEDIA" or "BT"




