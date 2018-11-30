## **_BalanceCoin_** 
(Data Access Layer)

***

In this part of the project included CoinRepository, CoinAddressRepository and CoinWithdrowRepository.

Each of them are implementing the "CRUD":
```Csharp
public int? Create(BalanceDbModel model){...} //interface implementation for Create Method
public bool Delete(BalanceDbModel model, uint id){...} //interface implementation for Delete Method
public bool Update(BalanceDbModel model){...} //interface implementation for Update Method
public List<BalanceDbModel> Select(BalanceDbModel model){...} //interface implementation for Select Method
```
