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

Besides them this part of the project is included **_IConFactory_** interface and **_CoinFactory _** class.   

IConFactory has this functions...   

````csharp
    AbstractCoin GetCoin(int id);
    AbstractCoin GetCoin(string name);
    List<AbstractCoin> GetCoins(bool? isCrypto = null, bool? IsMarket = null);
    List<AbstractCoin> GetMarketCoins(int market);
    bool CheckOrderBalance(int user, int coin);
````