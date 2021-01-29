# API v1
1. [List Supported Blockchains](#List-Supported-Blockchains)
2. [Get Blockchains Detail](#Get-Blockchains-Detail)
3. [List Supported Currencies](#List-Supported-Currencies)
4. [Get Currency Detail](#Get-Currency-Detail)
5. [List Supported Tokens](#List-Supported-Tokens)
6. [Get Token Detail](#Get-Token-Detail)
7. [Wallet Register](#Wallet-Register)
8. [Get Receive Address](#Get-Receive-Address)
9. [Get Change Address](#Get-Change-Address)
10. [Get Wallet Detail](#Get-Wallet-Detail)
11. [List Transactions](#List-Transactions)
12. [List Unconfirmed Transactions](#List-Unconfirmed-Transactions)
13. [Get Transaction Detail](#Get-Transaction-Detail)
14. [List Unspent Transaction Outputs](#List-Unspent-Transaction-Outputs)
15. [Get Fee](#Get-Fee)
16. [Get Gas Limit](#Get-Gas-Limit)
17. [Get Nonce](#Get-Nonce)
18. [Verify Transaction](#Verify-Transaction)
19. [Publish Transaction](#Publish-Transaction)

## Request Format
- HEADERS:
```json
```

- BODY
```json
```

## Response Format
- HEADERS:
```json
```

- BODY
```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Human-readable medium",
  "payload": {}
}
```

## Basic
### List Supported Blockchains
- PATH: /api/v1/blockchain
- BODY:
```json
(empty)
```
- RESPONSE:
```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Supported Blockchains",
  "payload": [
    {
      "blockchain_id": "80000000",
      "name": "Bitcoin",
      "coin_type": 0,
      "network_id": 0,
      "publish": true
    },
    {
      "blockchain_id": "80000001",
      "name": "Bitcoin Testnet",
      "coinType": 1,
      "network_id": 0,
      "publish": false
    },
    {
      "blockchain_id": "80000060",
      "name": "Ethereum",
      "coinType": 60,
      "network_id": 0,
      "publish": true
    },
    {
      "blockchain_id": "80000603",
      "name": "Ropsten",
      "coinType": 603,
      "network_id": 3,
      "publish": false
    },
    {
      "blockchain_id": "80003324",
      "name": "Cafeca",
      "coinType": 3324,
      "network_id": 0,
      "publish": true
    }
  ]
}
```

### Get Blockchain Detail
- PATH: /api/v1/blockchain
- BODY:
```json
```
- RESPONSE:
```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Blockchain Detail",
  "payload": {
    "blockchain_id"
  }
}
```

### List Supported Tokens
- PATH: /api/v1/blockchain/{blockchain_id}/token

### List Supported Currencies
- PATH: /api/v1/currency
- BODY:
```json
(empty)
```
- RESPONSE:
```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Supported Currencies",
  "payload": [
    {
      "currency_id": 
    }
  ]
}
```