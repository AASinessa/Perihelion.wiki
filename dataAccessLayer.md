## Data Access Layer
***
Data Access Layer is the Repository part.

It has 
1. **_BaseDBProxy_**  with this functions:
````Csharp
protected void Open(){...} //opening connection
protected void Open(string connectionString){...}
protected void Close(){...} //closing connection
````

2. **_ICrudRepository_** with this functions:
````Csharp
int? Create(T model);
bool Update(T model);
bool Delete(T model, uint id);
````

3. **_CrudRepository_**  is inherit from BaseDBProxy, and implement all functions of ICrudRepository interface:
````Csharp
public int? Create(T model,string storedProcedureName){...} //generic Create Method which inserts data into SQL
public bool Update(T model, string storedProcedureName){...}
public string Select(Dictionary<string, object> paramList, string storedProcedureName){...}
                                                            //generic Select Method which inserts data into SQL
````