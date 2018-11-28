## Balance
***
This part contains the **_IBalance_** interface and **_Balance_** class.

IBalance has this functions...
```csharp
public interface IBalanceLayer
    {
        BalanceEntity GetBalance(int id, int coinId);

        bool UpdateBalance(int userId, int coinId, decimal balance);

        void WithdrawMoney(int userId, int coinId, string address, decimal amount);

        List<DepositEntity> GetPendingDeposits(int userId);

        List<WithdrawEntity> GetPendingWithdraws(int userId);
    }
 ```
In the Balance.cs implemented all interface functions.

Beside of the interface implementation, the Balance.cs has its own functions.
```csharp
GetCoinBalance(int id,int coinId);
GetCoinResivedBalance((int id,int coinId);
```