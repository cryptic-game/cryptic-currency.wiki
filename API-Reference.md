# Wallets

## /create
### Creates a wallet
No parameters.

Responses:
- Success:
```json
{
  "time_stamp": "<Time stamp of the creation of the wallet>",
  "source_uuid": "<UUID of the wallet>",
  "key": "<Secure key of the wallet>",
  "amount": "<Amount of morphcoins on the wallet [number]>",
  "user_uuid": "<UUID of the owner of the wallet>"
}
```
- You already have a wallet
```json
{"error": "already_own_a_wallet"}
```

## /get
### Returns a wallet
Required parameters:
- `source_uuid`: UUID of the wallet
- `key` Secure key of the wallet

Responses:
- Success:
```json
{
  "time_stamp": "<Time stamp of the creation of the wallet>",
  "source_uuid": "<UUID of the wallet>",
  "key": "<Secure key of the wallet>",
  "amount": "<Amount of morphcoins on the wallet [number]>",
  "user_uuid": "<UUID of the owner of the wallet>",
  "transactions": [{
    "id": "<Number of the transaction [number]>",
    "time_stamp": "<Time stamp of the transaction>",
    "source_uuid": "<UUID of the source wallet>",
    "send_amount": "<Transaction amount of morphcoins [number]>",
    "destination_uuid": "<UUID of the destination wallet>",
    "usage": "<Description of the transaction>",
    "origin": "<Origin of the transaction (0 = from a user, 1 = from a crypto-miner) [number]>"
  }]
}
```
- `key` is wrong:
```json
{"error": "permission_denied"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /list
### Returns a list of all of your wallets
No parameters

Responses:
- Success:
```json
{
  "wallets": [
    "<UUID of the wallet>"
  ]
}
```

## /send
### Performs a transaction between two wallets
Required parameters:
- `source_uuid`: UUID of the source wallet
- `key` Secret key of the source wallet
- `send_amount` Amount of morphcoins to send from the source wallet to the destination wallet
- `destination_uuid`: UUID of the destination wallet

Optional parameters:
- `usage`: Description of the transaction

Responses:
- Success:
```json
{"ok": true}
```
- Source or destination UUID invalid:
```json
{"error": "unknown_source_or_destination"}
```
- Not enough morphcoins in the source wallet:
```json
{"error": "not_enough_coins"}
```
- `key` is wrong:
```json
{"error": "permission_denied"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /reset
### Deletes a wallet of yours without the key
Required parameters:
- `source_uuid`: UUID of the wallet to delete

Responses:
- Success:
```json
{"ok": true}
```
- Wallet UUID invalid:
```json
{"error": "unknown_source_or_destination"}
```
- The wallet does not belong to you:
```json
{"error": "permission_denied"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /delete
### Deletes an existing wallet with the secure key
Required parameters:
- `source_uuid`: UUID of the wallet to delete
- `key`: Secret key of the wallet

Responses:
- Success:
```json
{"ok": true}
```
- Wallet UUID is invalid or `key` is wrong:
```json
{"error": "unknown_source_or_destination"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /exists _[MS]_
### Returns whether a wallet exists
Required parameters:
- `source_uuid`: The UUID of the wallet

Responses:
- The wallet exists:
```json
{"exists": true}
```
- The wallet does not exist:
```json
{"exists": false}
```

## /put _[MS]_
### Performs a dummy transaction between a fake wallet and a real wallet
Required parameters:
- `amount` Amount of morphcoins the destination wallet should get
- `destination_uuid`: UUID of the destination wallet

Optional parameters:
- `create_transaction`: Whether a transaction should be created or just the coin amount should change on the wallet

Parameters if `create_transaction` is truthy:
- `source_uuid`: UUID of the (fake) source wallet
- `usage`: Description of the transaction
- `origin`: Origin of the transaction (0 = from a user, 1 = from a crypto-miner)

Responses:
- Success (without transaction):
```json
{"success": true}
```
- Success (with transaction):
```json
{
  "id": "<Number of the transaction [number]>",
  "time_stamp": "<Time stamp of the transaction>",
  "source_uuid": "<UUID of the source wallet>",
  "send_amount": "<Transaction amount of morphcoins [number]>",
  "destination_uuid": "<UUID of the destination wallet>",
  "usage": "<Description of the transaction>",
  "origin": "<Origin of the transaction (0 = from a user, 1 = from a crypto-miner) [number]>"
}
```
- Source or destination UUID invalid:
```json
{"error": "unknown_source_or_destination"}
```

## /dump _[MS]_
### Takes away morphcoins from a wallet to a fake wallet
Required parameters:
- `amount` Amount of morphcoins to take away from the destination
- `source_uuid`: UUID of the wallet to take coins away
- `key`: Secure key of the wallet to take coins away

Optional parameters:
- `create_transaction`: Whether a transaction should be created or just the coin amount should change on the wallet

Parameters if `create_transaction` is truthy:
- `destination_uuid`: UUID of the (fake) destination wallet
- `usage`: Description of the transaction
- `origin`: Origin of the transaction (0 = from a user, 1 = from a crypto-miner)


Responses:
- Success (without transaction):
```json
{"success": true}
```
- Success (with transaction):
```json
{
  "id": "<Number of the transaction [number]>",
  "time_stamp": "<Time stamp of the transaction>",
  "source_uuid": "<UUID of the source wallet>",
  "send_amount": "<Transaction amount of morphcoins [number]>",
  "destination_uuid": "<UUID of the destination wallet>",
  "usage": "<Description of the transaction>",
  "origin": "<Origin of the transaction (0 = from a user, 1 = from a crypto-miner) [number]>"
}
```
- Source or destination UUID invalid:
```json
{"error": "unknown_source_or_destination"}
```
- `key` is wrong:
```json
{"error": "permission_denied"}
```
- You want to take more coins than there are on the wallet:
```json
{"error": "not_enough_coins"}
```
