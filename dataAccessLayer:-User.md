## **_USER_** 
(Data Access Layer)

***
In the user part of the project included **_UserActionControlRepository_**, **_UserGroupRepository_**, **_UserProfileRepository_**, **_UserReferalRepository_**, **_UserRoleRepository_**, **_UserRoleMapRepository_**, **_UserVerificationImageRepository_** classes, which implements the CRUD. 
```Csharp
public int? Create(UserDbModel model){...}
public bool Update(UserDbModel model){...}
public bool Delete(UserDbModel model, uint id){...}
public List<UserDbModel> Select(string email = null, string referal = null){...}
```
Beside of them, there are **_UserBlockRepository_** , **_UserActivationRepository_** and **_UserVerificationRepository_** which in addition of the CRUD , have an activation checking function.
```Csharp
public bool Activate(int id){...}
```
**_UserRepository_** has tools for user creating, selecting, password changing.