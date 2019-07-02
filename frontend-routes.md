# Frontend Routes
Components are organized as follows:

+ `Root`
  + `App`
    + `NavBar`
    + (component)
    + `Footer`

The below routes - defined in `App` - will render components between `Navbar` and `Footer`

+ `/`
  + `Splash`
    + `ConversionCalculator`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `user/search`
  + `SearchComponent`
+ `/user/wallets`
  + `WalletIndex`
    + `WalletIndexItem`
+ `/user/transactions`
  + `TransactionIndex`
    + `TransactionIndexItem`
+ `user/currencies`
  + `ConversionCalculator`
  + `CurrencyRatesTable`