## Trade
***

In the trade folder included Trade and Graph parts.

The Trade part contains the ITrade interface and Trade class.

ITrade has this functions...

````Csharp
TradeCoinStatistic GetCoinStatistic(int market, int coin, int range);
List<OrderEntity> GetOpenOrders(int? market, int? coin, int? type, int? user, int? top);
List<OrderEntity> GetCloseOrders(int? market, int? coin, int? type, int? user, int? top);
bool IsMarketCoin(int market, int coin);
bool CancelOrders(List<OrderEntity> orders);
List<MarketEntity> GetMarkets();
bool CheckUserBalance(int user, int coin, decimal amount, int type);
decimal CalculateTotal(decimal price, decimal amount);
decimal CalculateFee(int user, decimal total, int market, int coin, int type);
decimal CalculateTotalPlusFee(decimal total, decimal fee);
OrderResultEntity AddOrder(OrderEntity order);
OrderResultEntity MatchOrder(OrderResultEntity order);
bool AddData(OrderEntity order);
````
Besides of the interface functions implementations the Trade has its own functions...
````Csharp
private List<OrderEntity> GetOrders(int? state, int? market, int? coin, int? type, int? user, int? top){...}
public TradeCoinStatistic GetCoinStatistic(int market, int coin, int range){...}
public decimal CalculateTotalPlusFee(decimal total, decimal fee){...}
````

The Graph part contains the IGraph interface and Graph class.

IGraph has this functions...
````Csharp
TradingViewConfig GetConfig();
TradingViewSymbolInfo GetSymbolInfo(string symbol);
TradingViewHistory GetHistory(string symbol, string resolution, long from, long to);
bool? UpdateHistory(int market, int trade, decimal openPrice, decimal closePrice, decimal lowPrice, decimal highPrice, 
                                                                                                         decimal value);
List<TradingViewMark> GetMarks(string symbol, string resolution, long from, long to);
Task<bool?> AddData(int market, int trade, decimal openPrice, decimal closePrice, decimal lowPrice, decimal highPrice, 
                                                                                           decimal value, DateTime date);
````
Besides of the interface functions implementations the Graph has its own function...

````Csharp
private List<string> GetResolutions(){...}
````