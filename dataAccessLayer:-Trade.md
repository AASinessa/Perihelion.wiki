## **_Support_** 
(Data Access Layer)

***
In this part of the project included **_TradeRepository_** and **_TradeProxy_** .
TradeRepository is implemented the "CRUD".
```Csharp
public int? Create(BalanceDbModel model){...} //interface implementation for Create Method
public bool Delete(BalanceDbModel model, uint id){...} //interface implementation for Delete Method
public bool Update(BalanceDbModel model){...} //interface implementation for Update Method
public List<BalanceDbModel> Select(BalanceDbModel model){...} //interface implementation for Select Method
```

The TradeProxy  has this functions:
``` Csharp
public List<OrderEntity> GetOrders(OrderProxyParamGetOrdersModel model){...}
public List<OrderEntity> GetMatches(OrderProxyParamGetMatchModel model){...}
public bool CloseOrders(OrderProxyParamCloseModel model){...}
public bool RemoveOrders(OrderProxyParamRemoveModel model){...}
public bool UpdateOrders(OrderProxyParamUpdateModel model){...}
public OrderEntity AddOrder(OrderProxyParamAddOrderModel model){...}
public void OpenOrder(BuyAndSellModel model){...}
public void OrderClose(string coinid){...}
public List<BuyAndSellModel> GetOpenOrders(string coin,int top){...}
public BuyAndSellModel GetOrderBuyKey(string key){...}
```
