## **_Graph_** 
(Data Access Layer)

***
This part of the project contains the **_TradingViewOHLCRepository_** class which is implementing the "CRUD".
```Csharp
public int? Create(BalanceDbModel model){...} //interface implementation for Create Method
public bool Delete(BalanceDbModel model, uint id){...} //interface implementation for Delete Method
public bool Update(BalanceDbModel model){...} //interface implementation for Update Method
public List<BalanceDbModel> Select(BalanceDbModel model){...} //interface implementation for Select Method
```