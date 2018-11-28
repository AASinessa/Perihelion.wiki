## COIN
***
This part contains the **_AbstractCoin_** abstract class and implementation for all coins witch was using in the project:
* BitCoin
* DogeCoin
* EthCoin
* LiteCoin
* MonaCoin
* UsdCoin

**_AbstractCoin_** abstract class is included the below abstract functions...
````csharp
public abstract string GetAddress(int userId);
public abstract List<DepositEntity> GetPendingDeposits(int userId);
public abstract TransactionEntity GetTransaction(string TransactionId);
public abstract string SendToAddress(string address, decimal amount);
public abstract bool IsWithdrawDone(string transactionId);
````         