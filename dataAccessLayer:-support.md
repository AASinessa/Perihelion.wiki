## **_Support_** 
(Data Access Layer)

***

In this part of the project included SupportRepository, SupportFeatureRepository, BugReportRepository and AddTokenRepository.

Each of them are implementing the "CRUD":
```Csharp
public int? Create(BalanceDbModel model){...} //interface implementation for Create Method
public bool Delete(BalanceDbModel model, uint id){...} //interface implementation for Delete Method
public bool Update(BalanceDbModel model){...} //interface implementation for Update Method
public List<BalanceDbModel> Select(BalanceDbModel model){...} //interface implementation for Select Method
```
Besides of them in this part included TextDataLayer with this functions:
```Csharp
public List<ArticleModel> GetTextsByType(int id){...}
public ArticleModel GetQuestionById(int id){...}
```