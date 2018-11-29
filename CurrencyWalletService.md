## CurrencyWalletService
***

This part of the project contains tools for all coins 
* BitCoin
* BitCoinCach
* DogeCoin
* EthCoin
* LiteCoin
* MonaCoin

Each of them contains those functions
````Csharp
public string GetAddressByAccount(string account){...}
public List<DepositEntity> GetPendingDeposits(string account){...}
public string SendToAddress(string address, decimal amount){...}
public GetTransactionResponse GetTransactionDetails(string transactionId){...}
````