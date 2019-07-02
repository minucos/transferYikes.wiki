# Database Schema

## `users`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, unique, indexed |
| `fname` | string | not null, indexed |
| `lname` | string | not null, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique, indexed |

+ Users have many accounts, and transactions
+ Users have one wallet

## `wallets`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `user_id` | integer | not null, foreign key, unique, indexed |

* Wallets belong to a User
* Wallets have many currencies and transactions

## `currencies`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `type` | float | not null, unique |
| `balance` | float | not null |
| `ord` | integer | not null |

* Currencies have many wallets and transactions

## `wallets_currencies`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `wallet_id` | integer | not null, foreign key |
| `currency_id` | integer | not null, foreign key |

* belongs to wallet and currency

## `transactions`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `description` | string | optional |
| `amount` | float | not null |
| `from_currency_id` | integer | not null |
| `to_currency_id` | integer | not null |
| `sender_id` | integer | not null, foreign key, indexed |
| `receiver_id` | integer | foreign key, indexed |

* Transactions belong to a sender(User) and receiver(User)
* Transactions belong to a from_currency(Currency) and to_currency(Currency)
* Transactions have one wallet