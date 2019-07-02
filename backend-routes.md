# Backend Routes

## HTML 
+ `GET` `/` `StaticPagesController`

## API Endpoints
### **`users`**
+ `GET` `/api/users/:id` returns a single user for the profile page
+ `POST` `/api/users/` signs up a new user

### **`session`**
+ `POST` `/api/session/` logs in a user
+ `DELETE` `/api/session/` logs out a user

### **`wallets`**
+ `GET` `/api/wallets/` returns all wallets for wallets index page
+ `GET` `/api/wallets/:id` returns a single wallets for wallets show page
+ `POST` `/api/wallets/` creates a new wallet
+ `PATCH` `/api/wallets/:id` edits a wallet
+ `DELETE` `/api/wallets/:id` removes a wallet

### **`currencies`**
+ `GET` `/api/currencies/` returns all currencies for currencies index page
+ `GET` `/api/currencies/:id` returns single currency for show page
+ `POST` `/api/currencies/` creates a new currency
+ `PATCH` `/api/currencies/:id` edits a currency
+ `DELETE` `/api/currencies/:id` removes a currency

### **`transactions`**
+ `GET` `/api/transactions/` returns all transactions for transactions index page
+ `GET` `/api/transactions/:id` returns single transaction for show page
+ `POST` `/api/transactions/` creates a new transaction