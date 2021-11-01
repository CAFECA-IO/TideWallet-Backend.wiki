## API List
### app
1. [List Supported Blockchains](#1-list-supported-blockchains)
2. [Get Blockchains Detail](#2-get-blockchains-detail)
3. [List Supported Currencies](#3-list-supported-currencies)
4. [Get Currency Detail](#4-get-currency-detail)
5. [List Supported Tokens](#5-list-supported-tokens)
6. [Get Token Detail](#6-get-token-detail)
7. [User Register](#7-user-register)
8. [Token Login](#8-token-login)
9. [Token Verify](#9-token-verify)
10. [Token Renew](#10-token-renew)
11. [Account Token Regist](#11-account-token-regist)
12. [Get Account List](#12-get-account-list)
13. [Get Account Detail](#13-get-account-detail)
14. [Get Receive Addres](#14-get-receive-addres)
15. [Get Change Address](#15-get-change-address)
16. [List Transactions](#16-list-transactions)
17. [Get Transaction Detail](#17-get-transaction-detail)
18. [List Unspent Transaction Outputs](#18-list-unspent-transaction-outputs)
19. [Get Fee](#19-get-fee)
20. [Get Gas Limit](#20-get-gas-limit)
21. [Get Nonce](#21-get-nonce)
22. [Publish Transaction](#22-publish-transaction)
23. [List Fiat Currency Rate](#23-list-fiat-currency-rate)
24. [List Crypto Currency Rate](#24-list-crypto-currency-rate)
25. [Get Token Info](#25-get-token-info)
26. [Apple/Android ID To UserID](#26-appleandroid-id-to-userid)

### system
2. [Get Bridge Receive Address](#2-Get-Bridge-Receive-Address)

### 統一 Response 格式

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Human-readable medium",
  "payload": {}
}
```

### 1. List Supported Blockchains

```
PATH: GET /api/v1/blockchain
```

> coin type - https://github.com/satoshilabs/slips/blob/master/slip-0044.md

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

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

### 2. Get Blockchain Detail

```
PATH: GET /api/v1/blockchain/{blockchain_id}
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Blockchain Detail",
  "payload": {
    "blockchain_id": "80000CFC",
    "name": "CAFECA",
    "coin_type": 0,
    "network_id": 0,
    "publish": true,
    "description": "CAFECA description",
    "block": 0,
    "start_block": 27000,
    "bip32_public": 0,
    "bip32_private": 0,
    "pubKeyHash": 0,
    "scriptHash": 0,
    "wif": 0,
    "avg_fee": "0"
  }
}
```

#### Error Code:

- 04000000 blockchain_id Not Found


### 3. List Supported Currencies

```
PATH: GET /api/v1/currency
```

> 法幣小數點參考 ISO 4217 Standard

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Supported Currencies",
  "payload": [
    {
      "currency_id": "5b1ea92e584bf50020130615",
      "name": "US Dollar",
      "symbol": "USD",
      "type": 0,
      "publish": true,
      "decimals": 2,
      "exchange_rate": "1",
      "icon": ""
    },
    {
      "currency_id": "5b1ea92e584bf50020130613",
      "name": "Yuan Renminbi",
      "symbol": "CNY",
      "type": 0,
      "publish": true,
      "decimals": 2,
      "exchange_rate": "0.28",
      "icon": ""
    },
    {
      "currency_id": "5b1ea92e584bf50020130ced",
      "name": "New Taiwan Dollar",
      "symbol": "TWD",
      "type": 0,
      "publish": true,
      "decimals": 2,
      "exchange_rate": "0.28",
      "icon": ""
    },
    {
      "currency_id": "5b1ea92e584bf500201307c3",
      "name": "Hong Kong Dollar",
      "symbol": "HKD",
      "type": 0,
      "publish": true,
      "decimals": 2,
      "exchange_rate": "0.28",
      "icon": ""
    },
    {
      "currency_id": "5b1ea92e584bf5002013061b",
      "name": "Yen",
      "symbol": "JPY",
      "type": 0,
      "publish": true,
      "decimals": 0,
      "exchange_rate": "0.28",
      "icon": ""
    },
    {
      "currency_id": "5b1ea92e584bf5002013061a",
      "name": "Euro",
      "symbol": "EUR",
      "type": 0,
      "publish": true,
      "decimals": 2,
      "exchange_rate": "0.28",
      "icon": ""
    },
    {
      "currency_id": "5b1ea92e584bf50020130612",
      "name": "Bitcoin",
      "symbol": "BTC",
      "type": 1,
      "publish": true,
      "decimals": 8,
      "exchange_rate": "0.28",
      "icon": "xxxxxxxxxxxxxxx"
    },
    {
      "currency_id": "5b755dacd5dd99000b3d92b2",
      "name": "Ethereum",
      "symbol": "ETH",
      "type": 1,
      "publish": true,
      "decimals": 18,
      "exchange_rate": "0.28",
      "icon": "xxxxxxxxxxxxxxxx"
    }
  ]
}
```

### 4. Get Currency Detail

```
PATH: GET /api/v1/currency/{currency_id}
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Currency Detail",
  "payload": {
    "currency_id": "5b1ea92e584bf50020130615",
    "blockchain_id": null,
    "name": "US Dollar",
    "symbol": "USD",
    "type": 0,
    "description": "USD description",
    "publish": true,
    "address": null,
    "decimals": 2,
    "total_supply": null,
    "exchange_rate": "1",
    "contract": null,
    "icon": null
  }
}
```

#### Error Code:

- 04000001 currency_id Not Found

### 5. List Supported Tokens

```
PATH: GET /api/v1/blockchain/{blockchain_id}/token
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Supported Tokens",
  "payload": [
    {
      "token_id": "5b1ea92e584bf50020130617",
      "blockchain_id": "80000060",
      "name": "Tether",
      "symbol": "USDT",
      "type": 2,
      "publish": true,
      "decimals": 2,
      "total_supply": "26,310,299,179", 
      "contract": "0x123456789...",
      "icon": "xxxxxxxxxxxxxxxx"
    },
    {
      "token_id": "5b1ea92e584bf50020130685",
      "blockchain_id": "80000060",
      "name": "Chainlink",
      "symbol": "LINK",
      "type": 2,
      "publish": true,
      "decimals": 2,
      "total_supply": "1,000,000,000", 
      "contract": "0x123456789...",
      "icon": "xxxxxxxxxxxxxxxx"
    },
    {
      "token_id": "5b1ea92e584bf50020130b28",
      "blockchain_id": "80000060",
      "name": "Dai",
      "symbol": "DAI",
      "type": 2,
      "publish": true,
      "decimals": 2,
      "total_supply": "1,619,686,135",
      "contract": "0x123456789...",
      "icon": "xxxxxxxxxxxxxxxx"
    },
    {
      "token_id": "5c0009411e24e600214f0eb1",
      "blockchain_id": "80000060",
      "name": "USD Coin",
      "symbol": "USDC",
      "type": 2,
      "publish": true,
      "decimals": 2,
      "total_supply": "5,767,712,364",
      "contract": "0x123456789...",
      "icon": "xxxxxxxxxxxxxxxx"
    },
    {
      "token_id": "5c00093e1e24e600214f0837",
      "blockchain_id": "80000060",
      "name": "Wrapped Bitcoin",
      "symbol": "WBTC",
      "type": 2,
      "publish": true,
      "decimals": 2,
      "total_supply": "115,721",
      "contract": "0x123456789...",
      "icon": "xxxxxxxxxxxxxxxx"
    },
    ...
  ]
}
```

#### Error Code:

- 04000000 blockchain_id Not Found
- 04000002 blockchain_id Has Not Token

### 6. Get Token Detail

```
PATH: GET /api/v1/blockchain/{blockchain_id}/token/{token_id}
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Token Detail",
  "payload": {
    "token_id": "5b1ea92e584bf50020130617",
    "blockchain_id": "80000060",
    "name": "Tether",
    "symbol": "USDT",
    "type": 1,
    "description": ".....",
    "publish": true,
    "decimals": 2,
    "total_supply": "26,310,299,179", 
    "exchange_rate": "1",
    "contract": "0x123456789...",
    "icon": "xxxxxxxxxxxxxxxx"
  }
}
```

#### Error Code:

- 04000000 blockchain_id Not Found
- 04000002 token_id Not Found
- 01000002 blockchain_id Has Not Token

### 7. User Regist

```
PATH: POST /api/v1/user
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "wallet_name": "測試錢包",
    "extend_public_key": "xxxxxxxxxxxxx...xxxxx",
    "install_id": "xxxxxxxxxxxxx...xxxxx",
    "app_uuid": "xxxxxxxxxxxxx...xxxxx"
}
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "User Regist",
  "payload": {
    "token": "xxxxx...xx",
    "tokenSecret": "xxxxx...xx",
    "user_id": "xxxxx...xx",
  }
}
```

#### Error Code:

- 02000000 user occupation


### 8. Token Login(尚未實作

```
PATH: POST /api/v1/token
```

#### Request Format

> app 使用 extend_public_key PATH: `m/44'/0'/0'/0/3324` 對 `login` 字串做簽名後的簽章

HEADERS:

```
(none)
```

BODY:

```json
{
  "signature": "xxxxxx....xxxxxxxxx"
}
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Token Renew",
  "payload": {
    "token": "xxxxx...xx",
    "tokenSecret": "xxxxx...xx",
  }
}
```

#### Error Code:

- 03000000 invalid access token
- 03000001 expired access token

### 9. Token Verify

```
PATH: GET /api/v1/token/verify?token={token}
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Token Verify",
  "payload": {
    "user_id": "xxxxxxxxxxxxx...xxxxx",
    "wallet_name": "測試錢包"
  }
}
```

#### Error Code:

- 03000000 invalid access token
- 03000001 expired access token

### 10. Token Renew

```
PATH: POST /api/v1/token/renew
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "token": "xxxxx...xx",
  "tokenSecret": "xxxxx...xx",
}
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Token Renew",
  "payload": {
    "user_id": "xxxxxxxxxxxxx...xxxxx",
    "token": "xxxxx...xx",
    "tokenSecret": "xxxxx...xx",
  }
}
```

#### Error Code:

- 03000001 expired access token
- 03000002 invalid access token secret

### 11. Account Token Regist

```
PATH: POST /api/v1/wallet/blockchain/{blockchain_id}/token/{currency_id}
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```json
{
  "contract": "0x123456789.......", // (OPTION，當用戶想新增的 token 不在 `List Supported Tokens` 中時)
}
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API 1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Account Token Regist",
    "payload": {
        "token_account_id": "7c04dd7f-8f00-4e05-b681-0b334a30ce0d"
    }
}
```

#### Error Code:

- 01000003 blockchain_id has not currency_id

### 12. Get Account List

```
PATH: GET /api/v1/wallet/accounts
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API 1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Get Account List",
    "payload": [
        {
            "account_id": "62d4a411-8915-4c31-879a-b00cbc2d07d2",
            "blockchain_id": "80000000",
            "network_id": 0,
            "currency_id": "5b1ea92e584bf50020130612",
            "balance": "0",
            "account_index": "0"
        },
        {
            "account_id": "925016db-727d-412f-a68f-81db8a8e05ea",
            "blockchain_id": "80000060",
            "network_id": 0,
            "currency_id": "5b755dacd5dd99000b3d92b2",
            "balance": "0",
            "account_index": "0"
        }
    ]
}
```

### 13. Get Account Detail

```
PATH: GET /api/v1/wallet/account/{currency_id}
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API 1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Get Account List",
    "payload": {
        "blockchain_id": "80000060",
        "currency_id": "5b755dacd5dd99000b3d92b2",
        "account_id": "925016db-727d-412f-a68f-81db8a8e05ea",
        "purpose": 44,
        "account_index": "0",
        "curve_type": 0,
        "balance": "0",
        "symbol": "ETH",
        "icon": "https://cdn.jsdelivr.net/gh/atomiclabs/cryptocurrency-icons@9ab8d6934b83a4aa8ae5e8711609a70ca0ab1b2b/32/icon/eth.png",
        "tokens": [
            {
                "account_token_id": "488c3047-ced5-4049-9967-8ececb41ced1",
                "token_id": "5b1ea92e584bf50020130617",
                "blockchain_id": "80000060",
                "name": "Tether",
                "symbol": "USDT",
                "type": 2,
                "publish": true,
                "decimals": 2,
                "total_supply": "26,310,299,179",
                "contract": "0xdAC17F958D2ee523a2206206994597C13D831ec7",
                "balance": "0"
            },
            {
                "account_token_id": "7c04dd7f-8f00-4e05-b681-0b334a30ce0d",
                "token_id": "5c00093e1e24e600214f0837",
                "blockchain_id": "80000060",
                "name": "Wrapped Bitcoin",
                "symbol": "WBTC",
                "type": 2,
                "publish": true,
                "decimals": 2,
                "total_supply": "115,721",
                "contract": "0x2260fac5e5542a773aa44fbcfedf7c193bc2c599",
                "balance": "0"
            }
        ]
    }
}
```

#### Error Code:

- 04000002 account_id Not Found

### 14. Get Receive Address

```
PATH: GET /api/v1/wallet/account/address/{account_id or token_account_id}/receive
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API 1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Get Receive Address",
    "payload": {
        "address": "0x253c7e53c775c76cb743c3b23579f840280085e6",
        "key_index": 0
    }
}
```

### 15. Get Change Address

```
PATH: GET /api/v1/wallet/account/address/{account_id or token_account_id}/change
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Change Address",
  "payload": {
    "address": "xxxxxxxxxxxxx...xxxxx",
    "change_index": 0
  }
}
```

### 16. List Transactions

```
PATH: GET /api/v1/wallet/account/txs/{account_id or token_account_id}
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API 1.0.0",
    "success": true,
    "code": "00000000",
    "message": "List Transactions",
    "payload": [
        {
            "txid": "4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b",
            "status": "success",
            "amount": "0.00986735",
            "symbol": "BTC",
            "direction": "send",
            "confirmations": 1944,
            "timestamp": 1612510071,
            "source_addresses": "[1wHoLpp5SGxLhQtmecBWJKS7wMKpFtTdM,1HFe8Eezn8x8rRLzujwDw6FF86RowGxRgz,1wHoLpp5SGxLhQtmecBWJKS7wMKpFtTdM]",
            "destination_addresses": "1Jy1L1XyFXDUnXU78yTzHbr4BUPVedyEMW",
            "fee": "0.00012548",
            "gas_price": null,
            "gas_used": null
        }
    ]
}
```

### 17. Get Transaction Detail（暫時保留，與 list 資料重複性太高）

```
PATH: GET /api/v1/wallet/account/tx/{txid}
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API 1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Get Transaction Detail",
    "payload": {
        "txid": "4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b",
        "status": "failed",
        "confirmations": 1944,
        "amount": "0.00986735",
        "blockchain_id": "80000000",
        "symbol": "BTC",
        "direction": "receive",
        "timestamp": 1612510071,
        "source_addresses": "[1wHoLpp5SGxLhQtmecBWJKS7wMKpFtTdM,1HFe8Eezn8x8rRLzujwDw6FF86RowGxRgz,1wHoLpp5SGxLhQtmecBWJKS7wMKpFtTdM]",
        "destination_addresses": "1Jy1L1XyFXDUnXU78yTzHbr4BUPVedyEMW",
        "fee": "0.00012548",
        "gas_price": null,
        "gas_used": null
    }
}
```

### 18. List Unspent Transaction Outputs


```
PATH: GET /api/v1/wallet/account/txs/uxto/{account_id or token_account_id}
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Unspent Transaction Outputs",
  "payload": [
    {
      "txid": "xxxxxxxxxxxxx...xxxxx",
      "UTXO_id": "xxxxxxxxxxxxx...xxxxx",
      "vout": 0,
      "type:": "legacy",
      "amount": "0.00003650",
      "script": "xxxxxxxxxxxxx...xxxxx",
      "timestamp": 1577122889,
      "chain_index": 0,
      "key_index": 0
    },
    {
      "txid": "xxxxxxxxxxxxx...xxxxx",
      "UTXO_id": "xxxxxxxxxxxxx...xxxxx",
      "vout": 0,
      "type:": "legacy",
      "amount": "0.00003650",
      "script": "xxxxxxxxxxxxx...xxxxx",
      "timestamp": 1577122889,
      "chain_index": 0,
      "key_index": 0
    }
  ]
}
```

### 19. Get Fee

```
PATH: GET /api/v1/blockchain/{blockchain_id}/fee
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Fee",
  "payload": {
      "slow": "100",
      "standard": "100",
      "fast": "100",
  }
}
```

### 20. Get Gas Limit

```
PATH: POST /api/v1/blockchain/{blockchain_id}/gas-limit
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "fromAddress" : "0x7857af2143cb06ddc1dab5d7844c9402e89717cb",
  "toAddress" : "0xc595B20EEC3d35E8f993d79262669F3ADb6328f7",
  "value" : "0.12",
  "data" : "24224747A80F225FD841E7AB2806A2FDF78525B58C1BC1F5D5A5D3943B4214B6C350CE0D973CAD81BD7A6E57048A487939D7CD6373BF8C9F3ADB6328f7"
}
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Fee",
  "payload": {
    "gasLimit": "fee"
  }
}
```

### 21. Get Nonce

```
PATH: GET /api/v1/blockchain/{blockchain_id}/address/{address}/nonce
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Nonce",
  "payload": {
    "nonce": "20"
  }
}
```

### 22. Publish Transaction

```
PATH: GET /api/v1/blockchain/:blockchain_id/push-tx/{account_id or token_account_id}
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```json
{
  "hex": "01000000010000000000000000000000000000000000000000000000000000000000000000ffffffff2d03a58605204d696e656420627920416e74506f6f6c20757361311f10b53620558903d80272a70c0000724c0600ffffffff010f9e5096000000001976a9142ef12bd2ac1416406d0e132e5bc8d0b02df3861b88ac00000000"
}
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Publish Transaction",
  "payload": {}
}
```

#### Error Code:

- 04000003 hex is require

### 23. List Fiat Currency Rate

```
PATH: GET /api/v1/fiats/rate
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Fiat Currency Rate",
  "payload": [
    {
      "currency_id": "5b1ea92e584bf50020130615",
      "name": "USD",
      "rate": "1"
    },
    {
      "currency_id": "5b1ea92e584bf50020130613",
      "name": "CNY",
      "rate": "0.14"
    },
    {
      "currency_id": "5b1ea92e584bf50020130ced",
      "name": "TWD",
      "rate": "0.03"
    },
    {
      "currency_id": "5b1ea92e584bf500201307c3",
      "name": "HKD",
      "rate": "0.14"
    },
    {
      "currency_id": "5b1ea92e584bf5002013061b",
      "name": "JPY",
      "rate": "0.01"
    },
  ]
}
```

### 24. List Crypto Currency Rate

```
PATH: GET /api/v1/crypto/rate
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Fiat Currency Rate",
  "payload": [
    {
      "currency_id": "5b1ea92e584bf50020130612",
      "name": "BTC",
      "rate": "46.54022018000002"
    }
  ]
}
```

### 25. Get Token Info

```
PATH: GET /api/v1/blockchain/:blockchain_id/contract/:contract?blockchain_id={blockchain_id}&contract={contract}
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API 1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Get Token Info",
  "payload": {
    "symbol": "WETH",
    "name": "Wrapped Ether",
    "contract": "0xc778417e063141139fce010982780140aa0cd5ab",
    "total_supply": "43842878851195836402931",
    "description": null,
    "imageUrl": "https://service.tidewallet.io/icon/ERC20.png"
  }
}
```

### 26. Apple/Android ID To UserID

```
PATH: GET /api/v1/user/id
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
{
  "id": "test1"
}
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API 1.0.0",
  "success": true,
  "code": "00000000",
  "message": "User App ID",
  "payload": {
    "user_id": "d4b3837b5f5e9657aa786e13",
    "user_secret": "a739312534b190cb6dee50f4"
  }
}
```

### 2. Get Bridge Receive Address

```
PATH: GET /api/v1/system/bridge/address/:account_id/receive
```

#### Request Format

HEADERS:

```
token: {token}
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API 1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Get Receive Address",
    "payload": {
        "address": "tb1qqsj8enwmhrzz9vwx34fhvm4nnhelh56qafp38k",
        "key_index": 5
    }
}
```
